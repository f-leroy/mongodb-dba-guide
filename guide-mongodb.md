# MongoDB — Guide technique

Un guide pour comprendre et exploiter **MongoDB** : le modèle de données, la haute disponibilité, la
sauvegarde, la performance, la supervision et la sécurité — expliqués par le **mécanisme**, pas par la
recette. Il s'adresse à toute personne technique (développeur, ops, DBA) qui veut savoir *comment ça marche
vraiment*.

> **Fiabilité des informations.** Chaque comportement non trivial renvoie à la **documentation officielle
> MongoDB** (liens 📎 en fin de section et en [Sources](#sources)). Les valeurs par défaut citées sont celles
> de **MongoDB 8.0** ; vérifiez toujours sur votre version avant de les appliquer en production. Quand un
> chiffre provient d'un test, il est signalé *« observé en lab »* et sert d'illustration, pas de garantie.

## Sommaire

1. [Le modèle document & la modélisation](#1-le-modèle-document--la-modélisation)
2. [Réplication : instance, replica set, oplog](#2-réplication--instance-replica-set-oplog)
3. [Haute disponibilité & failover](#3-haute-disponibilité--failover)
4. [Sauvegarde, restauration & PITR](#4-sauvegarde-restauration--pitr)
5. [Performance & index](#5-performance--index)
6. [Supervision & observabilité](#6-supervision--observabilité)
7. [Sécurité](#7-sécurité)
8. [Équivalences relationnel → MongoDB](#8-équivalences-relationnel--mongodb)
9. [Sources](#sources)

---

## 1. Le modèle document & la modélisation

MongoDB stocke des **documents** (format binaire **BSON**, proche du JSON) regroupés en **collections**. Un
document peut contenir des sous-documents et des tableaux imbriqués : une entité et ce qui la compose tiennent
souvent dans **un seul document**. Il n'y a **pas de schéma imposé** par défaut (deux documents d'une même
collection peuvent différer), mais on peut en imposer un avec la **validation de schéma** (`$jsonSchema`).

- Un document est limité à **16 Mo** ; au-delà, on utilise **GridFS**
  ([doc](https://www.mongodb.com/docs/manual/core/gridfs/)).
- Une opération **sur un seul document est atomique** — sans transaction. C'est un levier de conception
  majeur : *embarquer* ce qui doit changer ensemble donne l'atomicité gratuitement.

### La décision centrale : embarquer ou référencer

C'est *le* choix de modélisation MongoDB. Il ne se tranche pas au hasard mais selon le **motif d'accès** :

| Situation | Choix | Pourquoi |
|---|---|---|
| Données lues **ensemble**, relation « contient » (one-to-few) | **Embarquer** | une seule lecture, atomicité mono-document |
| Sous-ensemble **borné** et stable | **Embarquer** | pas de jointure, localité |
| Relation **one-to-many non bornée** (le tableau grossirait sans fin) | **Référencer** | évite la limite de 16 Mo et les tableaux qui explosent |
| Entité **partagée / accédée indépendamment** (many-to-many) | **Référencer** | une seule source de vérité |

> **Le fil conducteur : on modélise pour l'accès, pas pour normaliser.** À l'inverse du relationnel où l'on
> éclate d'abord puis on jointe, MongoDB récompense le regroupement de ce qui se lit ensemble. Une jointure
> reste possible côté serveur via `$lookup`, mais ce n'est pas le réflexe par défaut.

### Le pipeline d'agrégation

Pour transformer/agréger côté serveur, MongoDB utilise un **pipeline** : les documents traversent une suite
d'**étapes** (`$match` filtre, `$group` agrège, `$sort` trie, `$lookup` joint, `$project` remodèle…). Placer
les étapes **sélectives d'abord** (`$match`/`$sort` servis par un index **avant** `$group`) est la clé de la
performance ([doc](https://www.mongodb.com/docs/manual/aggregation/)).

📎 Réf. : [Documents](https://www.mongodb.com/docs/manual/core/document/) ·
[Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) ·
[Aggregation](https://www.mongodb.com/docs/manual/aggregation/)

---

## 2. Réplication : instance, replica set, oplog

Une **instance** (`mongod`) sert les requêtes. Un **replica set** regroupe plusieurs instances qui répliquent
les mêmes données pour la disponibilité. Et au cœur des deux : l'**oplog**.

### L'oplog, le journal de la réplication

L'**oplog** (`local.oplog.rs`) est une collection *cappée* (taille fixe) où le primaire journalise, dans
l'ordre et sous forme **idempotente**, toutes les écritures. C'est le **même** journal qui alimente la
réplication (les secondaires le rejouent) **et** la restauration à un instant précis (PITR).

```mermaid
flowchart LR
  APP["Application (driver)"] -->|écritures| P[("PRIMARY")]
  P -->|réplique l'oplog| S1[("SECONDARY")]
  P -->|réplique l'oplog| S2[("SECONDARY")]
  APP -.lectures selon readPreference.-> S1
```

- Taille de l'oplog par défaut : **5 % de l'espace disque libre**, borné entre 990 Mo et 50 Go
  ([doc](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)).
- La **fenêtre d'oplog** (durée d'historique conservée) détermine jusqu'où un secondaire peut **rattraper**
  sans resynchronisation complète, et jusqu'où remonte le **PITR**.

📎 Réf. : [Replica Set Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)

---

## 3. Haute disponibilité & failover

La haute disponibilité de MongoDB est **native** : les membres se surveillent par *heartbeats* et **élisent**
un primaire à la **majorité stricte**, sans orchestrateur externe. Le driver détecte la bascule et re-route
les écritures automatiquement.

### Quorum : un nombre impair de votants

Une élection exige une **majorité stricte** des membres votants (c'est aussi le sens de `w:"majority"`).

| Membres votants | Majorité requise | Survit à N pannes | Commentaire |
|---|---|---|---|
| 2 | 2 | 0 | inutile : perdre 1 nœud bloque les élections |
| **3** | **2** | **1** | minimum de production |
| 4 | 3 | 1 | pair = aucun gain vs 3, plus de surface de panne |
| 5 | 3 | 2 | tolère 2 pannes / multi-zones |

MongoDB autorise jusqu'à **7 membres votants** (et jusqu'à 50 membres au total)
([doc](https://www.mongodb.com/docs/manual/core/replica-set-architectures/)).

### Le délai d'élection dépend du *mode de disparition* du primaire

Point souvent mal compris : la vitesse de bascule change selon la façon dont le primaire disparaît.

```mermaid
sequenceDiagram
  participant P as PRIMARY
  participant S as SECONDARY
  Note over P,S: Arrêt gracieux (rs.stepDown / arrêt propre)
  P->>S: cède sa place (stepdown)
  S->>S: élection immédiate
  Note over S: nouveau PRIMARY en ~1 s
  Note over P,S: Panne brutale (crash / coupure réseau)
  P--xS: plus de heartbeat
  S->>S: attendre electionTimeoutMillis (défaut 10 s)
  S->>S: élection
  Note over S: nouveau PRIMARY en ~10 s
```

- **Arrêt gracieux** (`rs.stepDown()` ou arrêt propre) : le primaire prévient → élection quasi immédiate.
- **Panne brutale** : les secondaires ne constatent l'absence qu'après `electionTimeoutMillis`
  (**défaut 10 000 ms**, [doc](https://www.mongodb.com/docs/manual/reference/replica-set-configuration/#mongodb-rsconf-rsconf.settings.electionTimeoutMillis)).

> *Observé en lab* (replica set 3 nœuds, MongoDB 8.0) : arrêt gracieux → nouveau primaire en **~1 s** ;
> crash brutal → **~9,7 s**, cohérent avec le défaut de 10 s. Baisser `electionTimeoutMillis` raccourcit le
> trou mais augmente le risque de bascules parasites sur réseau lent.

### Durabilité : `w:"majority"`

Une écriture en `w:"majority"` n'est acquittée qu'après réplication sur la **majorité** des membres : elle
**survit à un failover** (pas de rollback). C'est le réglage de production ; `w:1` est plus rapide mais une
écriture non répliquée peut être **perdue** si le primaire tombe juste après
([doc](https://www.mongodb.com/docs/manual/reference/write-concern/)).

> ⚠️ Un **arbitre** (membre votant sans données) est incompatible avec `w:"majority"` (il ne peut pas
> acquitter les données → risque de rollback). En production, préférez un vrai secondaire.

📎 Réf. : [Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/) ·
[Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/)

---

## 4. Sauvegarde, restauration & PITR

MongoDB n'a pas d'outil monolithique unique ; trois approches cohabitent.

| Famille | Outil | Ce que c'est | PITR continu |
|---|---|---|---|
| Logique | `mongodump` / `mongorestore` | export BSON ; `--oplog` = cohérent à un instant | Non (un seul point) |
| Snapshot | `fsyncLock` + snapshot de volume | copie bit-à-bit du `dbPath` | Non (l'instant du snapshot) |
| Continu | **PBM** (Percona Backup for MongoDB) | snapshots + *oplog slicing* continu vers un stockage distant | **Oui** |

### Le motif universel : restaurer, puis rejouer

Comme sous n'importe quel moteur, une récupération à un instant précis se fait **en deux temps** :
(1) restaurer un snapshot, (2) **rejouer l'oplog** par-dessus jusqu'à l'instant cible.

```mermaid
flowchart LR
  SNAP["Snapshot"] -->|restore| D["Données à l'instant du snapshot"]
  OPL["Oplog (continu)"] -->|"replay jusqu'au point voulu"| D
  D --> R["Base au point voulu (PITR)"]
```

- **La fenêtre de PITR = la couverture d'oplog disponible.** Le PITR **exige un replica set** (pas d'oplog en
  standalone).
- `mongorestore --oplogReplay` rejoue l'oplog dans les **namespaces d'origine** : il est donc **incompatible**
  avec un renommage (`--nsFrom`/`--nsTo`).

📎 Réf. : [`mongodump`](https://www.mongodb.com/docs/database-tools/mongodump/) ·
[Back Up and Restore with Filesystem Snapshots](https://www.mongodb.com/docs/manual/tutorial/backup-with-filesystem-snapshots/)

---

## 5. Performance & index

Le nerf de la performance MongoDB tient dans un ratio : **documents examinés** vs **documents retournés**.
Sans index, une requête fait un **COLLSCAN** (elle lit toute la collection) ; avec le bon index, elle n'examine
que l'utile. `explain("executionStats")` donne les deux chiffres.

### Les trois nombres d'un plan

- `nReturned` — documents retournés.
- `totalKeysExamined` — entrées d'index parcourues.
- `totalDocsExamined` — documents lus. **L'idéal :** `totalDocsExamined ≈ nReturned`. Un `totalDocsExamined = 0`
  signifie **requête couverte** (servie par l'index seul).

```javascript
db.orders.find({ customer_id: 42 }).explain("executionStats")
// COLLSCAN : totalDocsExamined = toute la collection
// IXSCAN   : totalDocsExamined ≈ nReturned
```

> *Observé en lab* (collection de 200 000 documents) : sans index, `COLLSCAN` examine **200 000** documents ;
> avec un index sur `customer_id`, `IXSCAN` n'en examine que **44** (= le nombre retourné). Le temps varie avec
> la charge, mais **ce ratio, non** — c'est l'indicateur le plus fiable.

### ESR : l'ordre des clés d'un index composé

Un index composé sert une requête s'il respecte l'ordre **É**galité → **S**ort → **R**ange. Un index bien
ordonné **sert aussi le tri** (pas de tri en mémoire) :

```javascript
db.orders.createIndex({ customer_id: 1, amount: -1 })          // Égalité puis Sort
db.orders.find({ customer_id: 42 }).sort({ amount: -1 })       // servi entièrement par l'index
```

Pour **trouver** les requêtes lentes, le **profiler** : `db.setProfilingLevel(1, { slowms: 100 })` journalise
les opérations au-delà du seuil, avec leur `planSummary`.

📎 Réf. : [Analyze Query Performance](https://www.mongodb.com/docs/manual/tutorial/analyze-query-plan/) ·
[Indexes](https://www.mongodb.com/docs/manual/indexes/) ·
[Database Profiler](https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/)

---

## 6. Supervision & observabilité

Deux sources principales : `serverStatus()` (état agrégé de l'instance) et `currentOp()` (opérations en cours
*maintenant*, avec leur durée et ce qu'elles attendent).

| Signal | Où le lire | À surveiller |
|---|---|---|
| Connexions | `serverStatus().connections` | `current` proche de `available` = fuite applicative |
| Cache WiredTiger | `serverStatus().wiredTiger.cache` | évictions/lectures en hausse = working set qui déborde |
| Files d'attente | `serverStatus().globalLock.currentQueue` | `writers` durablement > 0 = saturation d'écriture |
| Opérations longues | `db.currentOp()` | `secs_running` élevé, `planSummary: COLLSCAN` |
| Lag de réplication | `rs.printSecondaryReplicationInfo()` | lag > fenêtre d'oplog → `RECOVERING` (resync complète) |

Le cache WiredTiger est dimensionné par défaut à **50 % de (RAM − 1 Go)**, avec un minimum de 256 Mo
([doc](https://www.mongodb.com/docs/manual/core/wiredtiger/)).

> **La contention MongoDB n'est pas un blocage relationnel.** MongoDB verrouille au **niveau document**
> (WiredTiger, MVCC). Deux écritures concurrentes sur le *même* document ne créent pas une file
> « bloqueur → bloqué » : la seconde reçoit un **`WriteConflict` transitoire** et le driver **réessaie**. On
> surveille donc le **taux de `writeConflicts`** et les opérations longues, pas un « verrou bloquant ».

📎 Réf. : [`serverStatus`](https://www.mongodb.com/docs/manual/reference/command/serverStatus/) ·
[Monitoring](https://www.mongodb.com/docs/manual/administration/monitoring/) ·
[WiredTiger](https://www.mongodb.com/docs/manual/core/wiredtiger/)

---

## 7. Sécurité

La sécurité se construit en couches, mais **tout commence par l'authentification**.

> ⚠️ **Le prérequis absolu.** Un `mongod` démarré **sans authentification** est une base **ouverte** : activez
> `security.authorization: enabled`. Ce n'est pas une option de durcissement, c'est le point de départ.

| Couche | Mécanisme |
|---|---|
| Authentification | **SCRAM-SHA-256** (défaut), x.509, LDAP/Kerberos (Enterprise) |
| Auth interne du cluster | **keyFile** ou x.509 (entre membres du replica set) |
| Autorisation | **RBAC** — rôles intégrés + personnalisés (moindre privilège) |
| En transit | TLS (`net.tls.mode: requireTLS`) |
| Au repos | chiffrement WiredTiger (Enterprise) ou chiffrement disque (LUKS, volume cloud) |
| Au niveau champ | **CSFLE** / **Queryable Encryption** (chiffrement côté client) |

Principe du moindre privilège : un **rôle par usage**, jamais `root`/`__system` pour une application.

```javascript
db.getSiblingDB("shop").createUser({
  user: "app", pwd: "…",
  roles: [ { db: "shop", role: "readWrite" } ]   // limité à sa base, aucun rôle d'admin
})
```

📎 Réf. : [Security Checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/) ·
[Role-Based Access Control](https://www.mongodb.com/docs/manual/core/authorization/) ·
[TLS/SSL](https://www.mongodb.com/docs/manual/tutorial/configure-ssl/)

---

## 8. Équivalences relationnel → MongoDB

Les concepts ont souvent un équivalent, mais les mots trompent.

| Relationnel | MongoDB | À retenir |
|---|---|---|
| Table / ligne | Collection / document | schéma **souple**, pas imposé |
| Schéma | Base (database) | pas de schéma au sens SQL |
| JOIN | Embarquer ou `$lookup` | on modélise pour l'accès plutôt que d'éclater par défaut |
| Transaction | Oui, depuis la 4.0 (replica set) | l'atomicité mono-document est native ; le multi-document est un outil ciblé |
| Index / plan d'exécution | Index / `explain` | ratio `docsExamined/nReturned` = juge de paix |
| Réplication + failover | Replica set (natif) | pas d'orchestrateur externe à installer |
| PITR (WAL / redo / journal) | oplog | même logique : restaurer puis rejouer |
| Isolation par verrous | MVCC document | contention = `WriteConflict`, pas de blocage |
| Partitionnement | Sharding (clé de shard) | mise à l'échelle **horizontale** des écritures |

Les fondamentaux (durabilité, sauvegarde, haute disponibilité, moindre privilège) restent identiques ; seuls
les leviers changent de nom.

---

## Sources

Toutes les références sont la **documentation officielle MongoDB** (version 8.0) :

- [Documents](https://www.mongodb.com/docs/manual/core/document/) · [Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/) · [Aggregation](https://www.mongodb.com/docs/manual/aggregation/) · [GridFS](https://www.mongodb.com/docs/manual/core/gridfs/)
- [Replica Set Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
- [Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
- [Replica Set Configuration](https://www.mongodb.com/docs/manual/reference/replica-set-configuration/)
- [Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/)
- [Analyze Query Performance](https://www.mongodb.com/docs/manual/tutorial/analyze-query-plan/)
- [Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [Database Profiler](https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/)
- [serverStatus](https://www.mongodb.com/docs/manual/reference/command/serverStatus/) · [Monitoring](https://www.mongodb.com/docs/manual/administration/monitoring/) · [WiredTiger](https://www.mongodb.com/docs/manual/core/wiredtiger/)
- [Security Checklist](https://www.mongodb.com/docs/manual/administration/security-checklist/) · [RBAC](https://www.mongodb.com/docs/manual/core/authorization/)
- [Sharding](https://www.mongodb.com/docs/manual/sharding/)

> Guide pédagogique indépendant, non affilié à MongoDB, Inc. Les mentions *« observé en lab »* proviennent de
> tests sur un replica set 3 nœuds (MongoDB 8.0) et illustrent un comportement documenté ; elles ne constituent
> pas un engagement de performance.
