# 61 — Tuning & performance MongoDB complet (runbook)

> Runbook **pédagogique et exhaustif** du tuning MongoDB : comprendre **comment lire un plan**
> (`explain`), pourquoi une requête fait un **COLLSCAN** ou un **IXSCAN**, ce qu'est une **requête couverte**,
> comment un **index composé** évite un tri en mémoire, et comment **repérer les requêtes lentes** avec le
> **profiler** — le tout **mesuré en réel**.
>
> Contexte de test : **MongoDB 8.0** (mongo-lab), collection `orders` de **200 000 documents**. Tags : 🟢 · 🟠 · 🔴.

## Les bases (à comprendre AVANT d'exécuter)

### Un seul principe : **ne pas lire les documents inutiles**
Le tuning MongoDB tient dans un ratio : **documents examinés** vs **documents retournés**. Sans index, une
requête fait un **COLLSCAN** (elle examine **toute** la collection). Avec le bon index, elle n'examine que
les documents utiles. `explain("executionStats")` donne les deux chiffres.

```mermaid
flowchart LR
  q["find({customer_id:42})"] --> plan["Query Planner"]
  plan -->|"pas d'index"| cs["COLLSCAN<br/>examine 200000 docs"]
  plan -->|"index {customer_id:1}"| ix["IXSCAN → FETCH<br/>examine 44 docs"]
  idx[("Index B-tree")] -.alimente.-> plan
```

### Les 3 chiffres d'`explain("executionStats")`
- **`nReturned`** : documents retournés.
- **`totalKeysExamined`** : entrées d'index parcourues.
- **`totalDocsExamined`** : documents lus. **L'idéal** : `totalDocsExamined ≈ nReturned` (on ne lit que
  l'utile) ; `totalDocsExamined = 0` = **requête couverte** (servie par l'index seul).

---

## Concepts essentiels

### Les stages d'un plan
| Stage | Sens | Signal |
|---|---|---|
| **COLLSCAN** | balaie toute la collection | 🔴 mauvais si sélectif |
| **IXSCAN** | parcourt un index | 🟢 bon |
| **FETCH** | va chercher le document après l'index | normal si l'index ne couvre pas la projection |
| **SORT** | tri **en mémoire** | 🟠 limité à **32 Mo** → au-delà, erreur sauf index/`allowDiskUse` |

### Sélectivité, ESR et index couvrant
- Un index sert une requête s'il respecte l'ordre **ESR** : **É**galité, puis **S**ort, puis **R**ange.
- Un **index composé** peut servir **le filtre ET le tri** → pas de stage `SORT` en mémoire.
- Une **requête couverte** (projection incluse dans l'index, `_id` exclu si besoin) ne lit **aucun**
  document (`totalDocsExamined=0`).

### Le profiler
`db.setProfilingLevel(1, {slowms:N})` journalise dans `system.profile` toute opération > N ms (avec son
`planSummary`). C'est l'outil pour **trouver** les requêtes lentes en conditions réelles.

---

## 1. Lire un plan — COLLSCAN (mesuré)
```javascript
db.orders.find({customer_id:42}).explain("executionStats")
```
**Avant index** (mesuré) — examine **toute** la collection :
```
stage=COLLSCAN  nReturned=44  totalDocsExamined=200000  ms=29
```

## 2. L'index — COLLSCAN → IXSCAN (mesuré)
```javascript
db.orders.createIndex({customer_id:1})
db.orders.find({customer_id:42}).explain("executionStats")
```
**Après** (mesuré) — n'examine que les documents utiles :
```
stage=FETCH  nReturned=44  totalKeysExamined=44  totalDocsExamined=44  ms=0
```
De **200 000 documents examinés à 44** (= `nReturned`), et de **29 ms à ~0 ms**.

## 3. Requête couverte — 0 document lu (mesuré)
```javascript
db.orders.find({customer_id:42}, {_id:0, customer_id:1}).explain("executionStats")
// totalDocsExamined = 0   ->  servie par l'index seul, aucun document lu
```

## 4. Index composé — tri **sans** SORT en mémoire (mesuré)
```javascript
db.orders.createIndex({customer_id:1, amount:-1})
db.orders.find({customer_id:42}).sort({amount:-1}).explain("executionStats")
// le tri est servi par l'index -> AUCUN stage SORT en mémoire (prouvé)
```
> 💡 Sans index adéquat, un `sort` sur > **32 Mo** échoue (`Sort exceeded memory limit`) sauf
> `allowDiskUse()`. Le bon index **supprime** le tri.

## 5. Trouver les requêtes lentes — le profiler (mesuré)
```javascript
db.setProfilingLevel(1, {slowms:0})           // journalise tout (lab) ; en prod : slowms:100
db.orders.find({amount:{$gt:999}}).toArray()
db.setProfilingLevel(0)
db.system.profile.find({}, {op:1, ns:1, millis:1, planSummary:1}).sort({ts:-1}).limit(5)
// mesuré : op=query ns=tuninglab.orders millis=14 plan=COLLSCAN  -> un COLLSCAN lent à indexer
```

---

## Optimisation (par profil)

| Profil | Leviers prioritaires | Piège |
|---|---|---|
| **OLTP applicatif** | index ESR (Égalité→Sort→Range), index **couvrants**, profiler (`slowms`) | trop d'index = écritures + RAM (chaque index en mémoire) |
| **Analytique / agrégation** | index sur les 1ᵉʳ stages du pipeline (`$match`/`$sort` **avant** `$group`), `allowDiskUse` | `$lookup`/`$unwind` non indexés = explosion |
| **Gros volume** | working set en RAM (WiredTiger cache ≈ 50 % RAM-1 Go), sharding par clé bien distribuée | clé de shard mal choisie = jumbo chunks/hotspot |

| Levier | Effet | Piège |
|---|---|---|
| Index sélectif / composé (ESR) | COLLSCAN → IXSCAN, supprime le SORT | ordre des clés capital (ESR) |
| Index **couvrant** + projection | `totalDocsExamined=0` | l'index doit contenir tous les champs projetés |
| Profiler (`slowms`) | trouve les requêtes lentes réelles | `slowms:0` en prod = surcharge (le mettre à 100) |
| **WiredTiger cache** dimensionné | working set en RAM | trop petit = évictions/disque |
| `hint()` | forcer un index si le planner se trompe | fige le plan → à réévaluer |

> Ordre de bataille : **profiler pour trouver → `explain` pour comprendre → index (ESR/couvrant) pour
> corriger → re-`explain`**. La cible : `totalDocsExamined ≈ nReturned`.

---

## Validation en réel

Exécuté sur **MongoDB 8.0** (mongo-lab, collection `orders` 200 000 documents), le **2026-08-05**.
✅ = exécuté et mesuré.

| Cas | Statut | Preuve |
|---|---|---|
| Lecture de plan `explain("executionStats")` | ✅ | COLLSCAN : `totalDocsExamined=200000`, `nReturned=44`, 29 ms |
| **Index : COLLSCAN → IXSCAN** | ✅ | `totalDocsExamined=44`, ~0 ms (de 200000 examinés à 44) |
| **Requête couverte** | ✅ | projection `{_id:0,customer_id:1}` → `totalDocsExamined=0` |
| **Index composé sert le tri** | ✅ | `sort({amount:-1})` sans stage `SORT` en mémoire |
| Profiler | ✅ | `system.profile` capture `op=query millis=14 plan=COLLSCAN` |

> **Finding** : la métrique reine est le **ratio `totalDocsExamined / nReturned`** — 200000/44 (catastrophe)
> → 44/44 (idéal) → 0/44 (couverte). Le temps varie avec la charge, ce ratio non.

## Sources
- MongoDB Manual — *Analyze Query Performance* (`explain`) : https://www.mongodb.com/docs/manual/tutorial/analyze-query-plan/
- MongoDB Manual — *Indexes* : https://www.mongodb.com/docs/manual/indexes/
- MongoDB Manual — *Create Indexes to Support Queries* (ESR, covered queries) : https://www.mongodb.com/docs/manual/tutorial/create-indexes-to-support-queries/
- MongoDB Manual — *Database Profiler* : https://www.mongodb.com/docs/manual/tutorial/manage-the-database-profiler/
- MongoDB Manual — *WiredTiger Storage Engine* (cache) : https://www.mongodb.com/docs/manual/core/wiredtiger/
