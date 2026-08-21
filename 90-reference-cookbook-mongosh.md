# Cookbook — diagnostics mongosh pour le DBA

Recettes `mongosh` prêtes à copier pour diagnostiquer un MongoDB en production,
sans tout connaître. Connexion : `mongosh -u siteadmin -p <pwd>
--authenticationDatabase admin` (+ `--tls --tlsCAFile <ca>` si TLS).

Tags : 🟢 lecture sans danger · 🟠 impact · 🔴 destructif.

---

## Réplication & santé
```javascript
rs.status()                              // 🟢 état des membres, lag, élections
rs.printSecondaryReplicationInfo()       // 🟢 retard de chaque secondaire
db.getReplicationInfo()                  // 🟢 taille + fenêtre d'oplog
db.hello()                               // 🟢 suis-je primaire ? isWritablePrimary
```

## Où passe la mémoire / le CPU
```javascript
db.serverStatus().wiredTiger.cache["bytes currently in the cache"]   // 🟢 cache utilisé
db.serverStatus().wiredTiger.concurrentTransactions                  // 🟢 tickets read/write dispo
db.serverStatus().connections                                        // 🟢 current vs available
db.serverStatus().opcounters                                         // 🟢 débit query/insert/update...
db.serverStatus().opLatencies                                        // 🟢 latences read/write/command
db.serverStatus().globalLock.currentQueue                            // 🟢 files d'attente
db.serverStatus().mem                                                // 🟢 résident/virtuel
```

## Opérations en cours (qui bloque ?)
```javascript
db.currentOp({ "active": true, "secs_running": { $gt: 5 } })   // 🟢 op longues (>5s)
db.killOp(<opid>)                                              // 🔴 tuer une op
```

## Requêtes lentes & index
```javascript
db.setProfilingLevel(1, { slowms: 100 })          // 🟠 profiler les op > 100ms
db.system.profile.find().sort({ ts: -1 }).limit(5)// 🟢 dernières op lentes
db.orders.find({status:"paid"}).explain("executionStats")   // 🟢 plan + COLLSCAN?
db.orders.getIndexes()                            // 🟢 index de la collection
db.orders.aggregate([{$indexStats:{}}])           // 🟢 index utilisés / inutilisés
db.orders.createIndex({ status:1, ts:1 })         // 🟠 créer un index (ESR)
db.orders.dropIndex("nom_index")                  // 🔴 supprimer un index
```

## Espace disque
```javascript
db.stats(1024*1024)                               // 🟢 dataSize/storageSize/fsUsed/fsTotal (MB)
db.orders.stats(1024*1024).freeStorageSize        // 🟢 espace récupérable (compact)
db.getSiblingDB("admin").aggregate([{$currentOp:{}}])  // 🟢 op cluster-wide
show dbs                                           // 🟢 tailles des bases
db.runCommand({ compact: "orders" })              // 🟠 compact (sur secondaire, fenêtre)
```

## Sécurité & utilisateurs
```javascript
db.getSiblingDB("admin").system.users.find({}, {user:1, roles:1})   // 🟢 users + rôles
db.getUsers()                                     // 🟢 users de la base courante
db.adminCommand({getParameter:1, authenticationMechanisms:1})       // 🟢 SCRAM-SHA-256 ?
db.adminCommand({getCmdLineOpts:1}).parsed.security                 // 🟢 authorization/JS/TLS
db.createUser({user:"app", pwd:"...", roles:[{db:"appdb",role:"readWrite"}]})  // 🟠 moindre privilège
```

## Sharding (sur un mongos)
```javascript
sh.status()                                       // 🟢 shards, balancer, distribution
db.adminCommand({ listShards: 1 })                // 🟢 shards + état
sh.getBalancerState()                             // 🟢 balancer actif ?
db.collection.getShardDistribution()              // 🟢 répartition des chunks
```

## Données (attention en prod)
```javascript
db.orders.countDocuments({ status: "paid" })      // 🟢 compte exact (filtré)
db.orders.estimatedDocumentCount()                // 🟢 compte approximatif rapide
db.orders.find({ ... }).limit(5).pretty()         // 🟢 échantillon
db.orders.deleteMany({ ... })                     // 🔴 suppression en masse
db.getSiblingDB("sales").dropDatabase()           // 🔴 DESTRUCTIF
```

---

> Règle d'or : sur un système en production, **toujours commencer par les commandes 🟢**
> (lecture) pour établir « sain vs cassé » avant toute action 🟠/🔴.
