# 81 — Supervision & observabilité MongoDB complète (runbook)

> Runbook **pédagogique et exhaustif** de la supervision MongoDB : **quoi surveiller** et **comment lire les
> signaux** — opérations en cours (`currentOp`), connexions & débit (`serverStatus`), **cache WiredTiger**,
> files d'attente (`globalLock`), contention et **réplication (lag)** — le tout **mesuré en réel**.
>
> Contexte de test : **MongoDB 8.0** (mongo-lab, replica set `rs0`). Tags : 🟢 lecture · 🟠 à surveiller · 🔴 P1.

## Les bases (à comprendre AVANT d'exécuter)

### Deux sources d'or : `serverStatus()` et `currentOp()`
- **`serverStatus()`** = l'état **agrégé** de l'instance (connexions, débit d'opérations, cache, verrous).
- **`currentOp()`** = les opérations **en cours** *maintenant* (avec leur durée et ce qu'elles attendent).

```mermaid
flowchart LR
  SS["serverStatus()<br/>connexions · opcounters · cache · globalLock"] --> D{Diagnostic}
  CO["currentOp()<br/>ops longues · waitingForLock"] --> D
  RS["rs.status() / lag"] --> D
  D --> ALERT["Alerte P1..P4"]
```

### La contention en MongoDB n'est **pas** un blocage classique
MongoDB verrouille au **niveau document** (WiredTiger, MVCC). Deux écritures concurrentes sur le **même
document** ne créent pas une file d'attente infinie comme en SQL : la seconde reçoit un **`WriteConflict`**
**transitoire** (le driver **réessaie**). On surveille donc les **`writeConflicts`** (dans `serverStatus`) et
les ops longues via `currentOp`, pas une « chaîne bloqueur→bloqué ».

---

## 1. Connexions & débit — `serverStatus()` (mesuré)
```javascript
const s = db.serverStatus();
s.connections            // { current, available, ... }
s.opcounters             // { query, insert, update, delete, ... }
```
**Mesuré** : `connections.current=5 / available=8187` ; `opcounters.query=107, insert=310002`.
🟠 `connections.current` qui approche la limite (`available` faible) = fuite de connexions applicative
(pooling mal réglé) → alerter.

## 2. Cache WiredTiger — le working set en RAM (mesuré)
```javascript
const c = db.serverStatus().wiredTiger.cache;
c["bytes currently in the cache"]     // utilisé
c["maximum bytes configured"]         // taille du cache (≈ 50 % RAM - 1 Go)
```
**Mesuré : 78,4 Mo / 5496 Mo.** 🟠 Signaux de pression : `bytes read into cache` élevé + `pages evicted`
qui grimpe = working set qui **déborde** → I/O disque. Surveiller aussi `wiredTiger.cache["tracked dirty
bytes in the cache"]` (> 5 % du cache = pression d'écriture).

## 3. Files d'attente — `globalLock` (mesuré)
```javascript
const g = db.serverStatus().globalLock;
g.currentQueue     // { total, readers, writers } en attente
g.activeClients    // { readers, writers } actifs
```
**Mesuré** : `currentQueue total=0` (aucune contention). 🔴 `currentQueue.writers` durablement > 0 =
saturation d'écriture (I/O, verrous) → P1.

## 4. Opérations en cours — `currentOp()` (mesuré)
```javascript
db.getSiblingDB("admin").aggregate([{$currentOp:{}}]).toArray()
  .filter(o => o.active && o.secs_running >= 1)          // ops > 1s
  .forEach(o => print(o.op, o.ns, o.secs_running, o.planSummary, o.waitingForLock));
```
**Prouvé en réel** — une requête lente capturée en direct :
```
op=query ns=supervlab.big secs_running=2 planSummary=COLLSCAN
```
🟠 Une op avec **`planSummary=COLLSCAN`** et `secs_running` élevé = requête à indexer (cf
[61-tuning](61-tuning-performance-complet.md)). `waitingForLock=true` = contention. Killer :
`db.killOp(opid)` après analyse.

## 5. Réplication — le lag (mesuré)
```javascript
rs.printSecondaryReplicationInfo()          // retard de chaque secondaire (secondes)
rs.status().members.forEach(m => print(m.name, m.stateStr, m.optimeDate));
db.getReplicationInfo()                      // fenêtre d'oplog (timeDiffHours)
```
**Mesuré** : `rs0`, membre `localhost:27017 PRIMARY` (lab mono-nœud). 🔴 Un secondaire dont le lag dépasse
la **fenêtre d'oplog** tombe en `RECOVERING` → **initial sync** complète (cf
[31-ha-replication](31-ha-replication-complet.md)).

---

## Seuils & alerting (par priorité)

| Signal | 🟢 sain | 🟠 P3/P2 | 🔴 P1 |
|---|---|---|---|
| `connections.current` | loin de la limite | 70–90 % | saturé (refus de connexion) |
| Cache WiredTiger | dirty < 5 %, peu d'évictions | évictions en hausse | working set >> cache (I/O) |
| `globalLock.currentQueue` | 0 | writers ponctuels | writers durables > 0 |
| Op longue (`currentOp`) | < 100 ms | quelques secondes | COLLSCAN long / `waitingForLock` |
| Lag réplication | ≈ 0 | croissant | > fenêtre d'oplog (RECOVERING) |
| `writeConflicts` (serverStatus) | rares | en hausse | flood (contention document chaud) |

| Levier de supervision | Effet | Piège |
|---|---|---|
| Profiler (`slowms`) | trouve les requêtes lentes (cf [61-tuning](61-tuning-performance-complet.md)) | `slowms:0` en prod = surcharge |
| Alerting `globalLock`/`writeConflicts` | détecte la contention | Mongo réessaie → surveiller le **taux**, pas une occurrence |
| `mongostat` / `mongotop` | débit temps réel par collection | à compléter par l'historisation |
| Exporter (Prometheus `mongodb_exporter`) | graphes/historique | dimensionner la rétention |

> Ordre de bataille : **`serverStatus` (macro) + `currentOp` (ops en cours) + lag réplication**, alerter par
> priorité, et comprendre que la contention Mongo se lit en **taux de `writeConflicts`**, pas en blocages.

---

## Validation en réel

Exécuté sur **MongoDB 8.0** (mongo-lab, RS `rs0`), le **2026-08-05**. ✅ = exécuté et mesuré.

| Cas | Statut | Preuve |
|---|---|---|
| Connexions & opcounters | ✅ | `connections.current=5/available=8187`, `opcounters.query=107` |
| Cache WiredTiger | ✅ | **78,4 Mo / 5496 Mo** configuré |
| `globalLock` files d'attente | ✅ | `currentQueue total=0` (pas de contention) |
| **Op lente capturée (`currentOp`)** | ✅ | `op=query ns=supervlab.big secs_running=2 planSummary=COLLSCAN` |
| Réplication (`rs.status`) | ✅ | `rs0` PRIMARY (lab mono-nœud → lag non démontré) |

> **Finding** : contrairement aux moteurs relationnels, MongoDB **n'exhibe pas** de chaîne bloqueur→bloqué
> pour un conflit d'écriture — il renvoie un **`WriteConflict`** transitoire (le driver réessaie). On
> supervise donc le **taux de `writeConflicts`** et les ops longues (`currentOp`), pas un `blocking_session`.

## Sources
- MongoDB Manual — `serverStatus` : https://www.mongodb.com/docs/manual/reference/command/serverStatus/
- MongoDB Manual — `currentOp` : https://www.mongodb.com/docs/manual/reference/method/db.currentOp/
- MongoDB Manual — *WiredTiger cache* : https://www.mongodb.com/docs/manual/core/wiredtiger/
- MongoDB Manual — *Monitoring for MongoDB* : https://www.mongodb.com/docs/manual/administration/monitoring/
- MongoDB Manual — *Check Replication Lag* : https://www.mongodb.com/docs/manual/tutorial/troubleshoot-replica-sets/#check-the-replication-lag
