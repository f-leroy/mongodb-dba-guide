# 31 — Haute disponibilité & réplication MongoDB complètes (runbook)

> Runbook **pédagogique et exhaustif** de la HA MongoDB : comprendre le *mécanisme* du replica set
> (oplog, élections, quorum), le configurer, et surtout **jouer les scénarios de bascule** —
> switchover planifié, failover sur panne, retour d'un nœud — avec leurs subtilités et leurs vrais
> délais mesurés. L'oplog est le socle commun de la réplication et de la sauvegarde.
>
> Contexte : **MongoDB 8.0**, **replica set** `rs0` à **3 membres** (`mongo1`/`mongo2`/`mongo3`),
> auth `keyFile` + utilisateur `admin`. Tags : 🟢 sans danger · 🟠 impact/à planifier · 🔴 bascule.
> Se connecter : `mongosh -u admin -p … --authenticationDatabase admin`, ou via l'URI du replica set
> `mongodb://…@mongo1,mongo2,mongo3/?replicaSet=rs0` (le driver suit le primaire courant).

## Les bases (à comprendre AVANT d'exécuter)

### La HA MongoDB est *native* — pas de composant externe
Contrairement à PostgreSQL (qui a besoin de **Patroni** + un DCS comme etcd pour orchestrer la bascule),
un replica set MongoDB **s'auto-gère** : les membres se surveillent par *heartbeats* et **élisent** un
primaire **à la majorité**. Aucun agent externe, aucun VIP à basculer — le **driver applicatif** découvre
la topologie et re-route les écritures vers le nouveau primaire tout seul.

```mermaid
flowchart LR
  app["Driver applicatif<br/>(retryWrites=true)"] -->|écritures| P[("PRIMARY<br/>mongo1")]
  P -->|réplique l'oplog| S1[("SECONDARY<br/>mongo2")]
  P -->|réplique l'oplog| S2[("SECONDARY<br/>mongo3")]
  S1 -.heartbeat 2s.- P
  S2 -.heartbeat 2s.- P
  app -.lectures selon readPreference.-> S1
```

- **1 PRIMARY** accepte les écritures ; les **SECONDARY** appliquent l'**oplog** du primaire.
- Panne du primaire → au bout de `electionTimeoutMillis`, les secondaires **élisent** un nouveau primaire.
- Le driver **détecte** la bascule (il maintient une vue de la topologie) et re-route automatiquement.

### L'oplog : le moteur de la réplication (et du PITR)
L'**oplog** (`local.oplog.rs`) est une collection **cappée** (taille fixe) où le primaire journalise,
dans l'ordre, **toutes les écritures** sous une forme **idempotente**. Chaque secondaire lit l'oplog du
primaire (ou d'un autre secondaire — *chained replication*) et le **rejoue**. C'est le **même** journal
qui sert au PITR (voir le [Guide technique, §Sauvegarde & PITR](guide-mongodb.md#4-sauvegarde-restauration--pitr)).

- La **fenêtre d'oplog** = la durée d'historique que couvre l'oplog. Un secondaire qui prend plus de
  retard que cette fenêtre **tombe** (état `RECOVERING`) et doit refaire une **initial sync** complète.
- Taille par défaut : **5 % de l'espace disque libre** (borné 990 Mo → 50 Go). Mesuré sur ce lab :
  **~13 Go** (`db.getSiblingDB("local").oplog.rs.stats().maxSize`).

### Quorum : pourquoi un nombre **impair** de votants
Une élection exige une **majorité stricte** des membres votants. C'est aussi le sens de `w:"majority"`
en écriture. Il faut donc raisonner en **majorité**, pas en « nombre de survivants » :

| Membres votants | Majorité requise | Survit à N pannes | Commentaire |
|---|---|---|---|
| 2 | 2 | **0** | inutile : perdre 1 nœud bloque les élections ET `w:majority` |
| **3** | **2** | **1** | minimum prod (ce lab) |
| 4 | 3 | 1 | pair = **aucun** gain vs 3, double la surface de panne |
| **5** | **3** | **2** | pour tolérer 2 pannes (ou 2 zones + 1 arbitre) |
| 7 | 4 | 3 | maximum de **7 votants** (jusqu'à 50 membres au total) |

> Règle : **toujours un nombre impair de votants**. Un nombre pair n'ajoute pas de tolérance et augmente
> le risque de perte de quorum.

---

## Concepts essentiels

### `priority` et `votes` — qui peut devenir primaire, qui vote
- `priority` (0–1000, défaut **1**) : plus elle est haute, plus le membre est **favorisé** à l'élection.
  `priority: 0` = le membre **ne peut jamais** devenir primaire (mais réplique et vote encore).
- `votes` (0 ou 1) : `votes: 0` = membre **non votant** (obligatoire au-delà de 7 votants ;
  `votes:0` **impose** `priority:0`).
- Le vainqueur d'une élection = le membre **éligible** (priorité > 0, à jour) avec l'**oplog le plus
  avancé** ; à oplog égal, la **priorité** départage.

### Membres spéciaux
| Type | Config | Usage | Piège |
|---|---|---|---|
| **Secondaire caché** | `hidden:true, priority:0` | reporting/backup dédié, invisible du driver | ne prend jamais de trafic applicatif |
| **Secondaire retardé** | `secondaryDelaySecs:N, hidden:true, priority:0` | filet anti-erreur humaine (fenêtre de retour arrière) | retarde d'autant le rattrapage |
| **Arbitre** | `arbiterOnly:true` | complète un quorum **sans stocker de données** (VM légère) | 🔴 **incompatible avec `w:majority`** : il ne peut pas accuser réception des données → risque de **rollback**. À éviter en prod, préférer un vrai secondaire |

### Durabilité — `w:"majority"` (le réglage de prod)
Une écriture en `w:"majority"` n'est **acquittée** qu'après avoir été répliquée sur la **majorité** des
membres porteurs de données. Conséquence : elle **survit à un failover** (le nouveau primaire, élu parmi
la majorité, la possède déjà) → **pas de rollback**. `w:1` (acquittement par le seul primaire) est plus
rapide mais une écriture non encore répliquée est **perdue** (rollback) si le primaire tombe juste après.

- Complément lecture : `readConcern:"majority"` = ne lit que des données **confirmées par la majorité**
  (donc non susceptibles d'être annulées par un rollback).
- `catchUpTimeoutMillis` (mesuré : **-1** = illimité) : le primaire fraîchement élu **rattrape** d'abord
  l'oplog le plus avancé connu **avant** d'accepter des écritures → minimise les rollbacks.

### Lectures — `readPreference`
| Valeur | Effet |
|---|---|
| `primary` (défaut) | cohérent, tout sur le primaire |
| `primaryPreferred` | primaire, bascule sur un secondaire si le primaire est down |
| `secondary` / `secondaryPreferred` | **décharge** le primaire, mais lectures potentiellement **en retard** (lag) |
| `nearest` | latence minimale (primaire OU secondaire), selon le `localThresholdMS` |

⚠️ Lire sur un secondaire = accepter des données **éventuellement anciennes**. À réserver aux usages
tolérants (reporting, analytics), **jamais** au *read-after-write*.

### Détection de panne — les *heartbeats*
Chaque membre envoie un heartbeat aux autres toutes les `heartbeatIntervalMillis` (**2 s**). Si le
primaire reste injoignable au-delà de `electionTimeoutMillis` (**10 s**), un secondaire se déclare
candidat et lance une élection. **D'où la nuance capitale** (voir §Scénarios) entre un **arrêt gracieux**
(le primaire cède sa place *immédiatement*) et un **crash brutal** (il faut attendre les ~10 s).

---

## 1. Configurer un replica set 🟠

### 1.1 Initier (3 membres)
```javascript
// Sur le futur mongo1 (exception localhost au 1er démarrage) :
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "mongo1:27017" },
    { _id: 1, host: "mongo2:27017" },
    { _id: 2, host: "mongo3:27017" }
  ]
})
rs.status()                       // attendre 1 PRIMARY + 2 SECONDARY
```
> 🟠 **Astuce** : certains outils d'automatisation ignorent la **priorité par membre** passée à
> `rs.initiate()`. En cas de doute, initier avec les membres de base puis ajuster `priority`/`votes` via
> `rs.reconfig()` (voir §1.3).

### 1.2 Ajouter / retirer / typer un membre
```javascript
rs.add("mongo4:27017")                                   // secondaire standard
rs.add({ host: "mongo5:27017", priority: 0, votes: 0 })  // non votant (read scaling)
rs.addArb("arb:27017")                                   // arbitre (⚠️ voir w:majority)
rs.remove("mongo4:27017")
```

### 1.3 Reconfigurer priorité / rôle (sans réinitialiser)
```javascript
cfg = rs.conf()
cfg.members[2].priority = 0            // mongo3 ne sera jamais primaire
cfg.members[2].hidden   = true         // ... et invisible du driver (backup dédié)
cfg.members[2].secondaryDelaySecs = 3600   // ... retardé d'1h (filet anti-erreur)
rs.reconfig(cfg)                       // 🟠 peut déclencher une brève ré-élection
```

### 1.4 Vérifier la configuration effective
```javascript
rs.conf().members.forEach(m =>
  print(m.host + " priority=" + m.priority + " votes=" + m.votes + " hidden=" + m.hidden))
rs.conf().settings.electionTimeoutMillis   // 10000 par défaut
```

---

## 2. Scénarios de bascule

### 2.1 Switchover planifié (maintenance) 🔴 — `rs.stepDown()`
Pour patcher/redémarrer le primaire **sans coupure subie** : on lui demande de **céder sa place**. Il
déclenche une élection **immédiate** (pas d'attente des 10 s) après s'être assuré qu'un secondaire est
assez à jour.
```javascript
// Sur le PRIMARY :
rs.stepDown(60)     // se retire pour 60 s (ne se re-présentera pas avant) → un secondaire est élu
```
Puis on effectue la maintenance sur l'**ancien** primaire (désormais secondaire), et on rebascule au
besoin. **Vérifier côté applicatif** que `retryWrites=true` absorbe la micro-coupure.

### 2.2 Failover sur panne 🔴 — gracieux vs brutal (mesuré en réel)
C'est **la** distinction à comprendre. Le délai d'élection **dépend de la façon dont le primaire meurt** :

```mermaid
sequenceDiagram
  participant P as PRIMARY (mongo1)
  participant S as SECONDARY (mongo2/3)
  Note over P,S: Arrêt GRACIEUX (SIGTERM / rs.stepDown)
  P->>S: "je cède ma place" (stepdown)
  S->>S: élection immédiate
  Note over S: nouveau PRIMARY en ~1 s
  Note over P,S: Crash BRUTAL (SIGKILL / coupure réseau)
  P--xS: plus de heartbeat (silence)
  S->>S: attendre electionTimeoutMillis (10 s)
  S->>S: élection
  Note over S: nouveau PRIMARY en ~10 s
```

- **Arrêt gracieux** (`docker stop` = SIGTERM, ou `rs.stepDown`) : le primaire **prévient** → élection
  quasi-immédiate. Mesuré : nouveau primaire en **~1 s**.
- **Crash brutal** (`docker kill -9`, coupure réseau, panne matérielle) : aucun stepdown, les secondaires
  ne constatent l'absence qu'après `electionTimeoutMillis`. Mesuré : nouveau primaire en **9,74 s** ≈ 10 s.

> 🟠 **Levier de tuning** : baisser `electionTimeoutMillis` (ex. 5000) raccourcit le trou sur crash, mais
> **augmente le risque de faux positifs** (une micro-latence réseau déclenche une élection inutile). Ne
> pas descendre trop bas sur des liens WAN.

### 2.3 Continuité d'écriture pendant la panne
Tant que la **majorité survit** (2/3 ici), le cluster **reste inscriptible** dès le nouveau primaire élu,
`w:majority` compris — prouvé en réel (insert `w:majority` accepté pendant que `mongo1` était down).
Si l'on **perd la majorité** (2 nœuds sur 3), le survivant passe **SECONDARY read-only** : plus d'écriture
possible (c'est **volontaire** — éviter un *split-brain*).

### 2.4 Retour d'un nœud & rollback
- Un nœud réparé qui redémarre **rejoint en SECONDARY** et **rattrape** l'oplog manqué (prouvé :
  `mongo1` revenu voit bien les 2 docs écrits pendant son absence). S'il a trop de retard (> fenêtre
  d'oplog) → **initial sync** complète.
- 🔴 **Rollback** : si l'ancien primaire avait accepté des écritures `w:1` **non** répliquées avant de
  tomber, elles sont **annulées** à son retour (écrites dans un fichier `rollback/`). C'est **exactement**
  ce que `w:majority` évite.

---

## 3. Vérifier la santé & le lag

```javascript
rs.status().members.forEach(m =>              // état + rôle de chaque membre
  print(m.name + " => " + m.stateStr + " (health=" + m.health + ")"))
rs.printSecondaryReplicationInfo()            // retard de CHAQUE secondaire (en secondes)
db.getReplicationInfo()                       // taille & fenêtre de l'oplog (timeDiffHours)
db.hello().isWritablePrimary                  // suis-je le primaire inscriptible ?
```
**Seuils** (cf [catalogue de supervision](guide-mongodb.md) §B) : lag soutenu > 120 s = **P2** ;
lag > fenêtre_oplog / 2 = **P1** (le secondaire va tomber) ; fenêtre d'oplog < 24 h = **P3** (agrandir).

---

## Optimisation (vérifiée)

### Disponibilité / rapidité de bascule
| Levier | Effet | Piège |
|---|---|---|
| Nombre **impair** de votants ≥ 3 | tolérance de panne réelle | pair = 0 gain, +surface |
| `electionTimeoutMillis` ↓ | trou de failover plus court sur crash | faux positifs sur WAN (élections parasites) |
| `priority` différenciée | primaire préféré (nœud le plus puissant / bonne zone) | à oplog égal seulement |
| **Répartir sur zones** | survit à la perte d'une zone (si majorité ailleurs) | 2 zones = besoin d'un arbitre/3ᵉ zone pour le quorum |
| `retryWrites=true` / `retryReads=true` (driver) | l'appli absorbe la micro-coupure d'élection | activer aussi côté appli, pas que serveur |

### Performance & montée en charge
| Levier | Effet | Piège |
|---|---|---|
| Secondaires en `readPreference=secondary(Preferred)` | **décharge** le primaire (reporting/analytics) | données **en retard** (lag) — jamais pour read-after-write |
| Membres **non votants** `votes:0, priority:0` | +répliques de lecture au-delà de 7 votants | ne comptent pas dans le quorum |
| **Chained replication** (défaut on) | un secondaire réplique d'un autre → soulage le primaire en WAN | +1 saut de latence ; désactivable (`settings.chainingAllowed`) |
| **Oplog plus grand** | fenêtre de rattrapage + de PITR plus large | consomme du disque (déjà ~13 Go ici) |
| `w:1` au lieu de `w:majority` | écritures plus rapides | **perte possible** au failover (rollback) — réservé aux données jetables |

> Compromis central : **`w:majority` + `readPreference=primary`** = cohérence et zéro perte (prod par
> défaut). On ne relâche (`w:1`, lectures secondaires) que par cas d'usage assumé.

---

## Validation en réel

Exécuté sur **MongoDB 8.0** (replica set `rs0` **3 nœuds** `lab-mongo1/2/3`, auth `keyFile`), le
**2026-08-05**. ✅ = exécuté et mesuré · 🔬 = doc/sources vérifiées, non rejoué ici.

| Cas | Statut | Preuve |
|---|---|---|
| Init RS 3 nœuds + élection | ✅ | `mongo1 PRIMARY`, `mongo2`/`mongo3` `SECONDARY` |
| Quorum & config | ✅ | 3× `priority=1 votes=1` ; `electionTimeoutMillis=10000`, `heartbeatIntervalMillis=2000`, `catchUpTimeoutMillis=-1` ; oplog **13 064 Mo** |
| `w:"majority"` (majorité 2/3) | ✅ | insert `{w:"majority"}` acquitté |
| **Switchover / failover gracieux** | ✅ | `docker stop mongo1` → **mongo2 élu en ~1 s** (stepdown SIGTERM) |
| **Continuité d'écriture pendant la panne** | ✅ | insert `w:majority` **accepté** pendant l'absence de mongo1 (2/3 dispo) → 2 docs |
| **Failover sur crash brutal** | ✅ | `docker kill -9 mongo2` → **mongo1 élu en 9,74 s** ≈ `electionTimeoutMillis` |
| Retour d'un nœud + rattrapage | ✅ | mongo1 redémarré revient **SECONDARY** et voit **les 2 docs** (cohérence) |
| Arbitre + `w:majority` (rollback) | 🔬 | comportement documenté (arbitre ne peut acquitter les données) — non provoqué ici |
| Membre retardé / caché | 🔬 | `secondaryDelaySecs` / `hidden` — syntaxe vérifiée, non déployée dans ce lab |

> **Findings du test** : (1) le **délai d'élection dépend du mode de mort** du primaire — arrêt gracieux
> ≈ 1 s (stepdown), crash SIGKILL ≈ 10 s (`electionTimeoutMillis`). (2) Tant que la **majorité** survit,
> le cluster reste **inscriptible** `w:majority` ; perdre la majorité passe le survivant **read-only**
> (anti split-brain, volontaire). (3) Un nœud de retour **rattrape** l'oplog manqué sans intervention.

## Sources
- MongoDB Manual — *Replica Set Elections* : https://www.mongodb.com/docs/manual/core/replica-set-elections/
- MongoDB Manual — *Replica Set Members* (priority, votes, hidden, delayed, arbiter) : https://www.mongodb.com/docs/manual/core/replica-set-members/
- MongoDB Manual — *Replica Set Oplog* : https://www.mongodb.com/docs/manual/core/replica-set-oplog/
- MongoDB Manual — *Write Concern* (`w:"majority"`) : https://www.mongodb.com/docs/manual/reference/write-concern/
- MongoDB Manual — *Read Preference* : https://www.mongodb.com/docs/manual/core/read-preference/
- MongoDB Manual — *Rollbacks During Replica Set Failover* : https://www.mongodb.com/docs/manual/core/replica-set-rollbacks/
- MongoDB Manual — *Replica Set Configuration* (`settings.electionTimeoutMillis`, `catchUpTimeoutMillis`) : https://www.mongodb.com/docs/manual/reference/replica-set-configuration/
