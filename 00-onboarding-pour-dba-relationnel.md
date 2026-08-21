# MongoDB pour un DBA Oracle / SQL Server / PostgreSQL

> 📘 Pour le socle conceptuel complet et vérifié (modèle document, réplication, HA, backup, perf, sécurité),
> voir le [**Guide technique MongoDB**](guide-mongodb.md).


Ce que change MongoDB quand on vient du relationnel. L'objectif : éviter les
contresens qui font mal en prod. Le vocabulaire est différent, le **modèle de
données** l'est encore plus.

---

## 1. Le vocabulaire

| Relationnel | MongoDB |
|---|---|
| Base (schema) | **Database** |
| Table | **Collection** |
| Ligne (row) | **Document** (BSON, ~JSON) |
| Colonne | **Champ** (field) |
| Clé primaire | **`_id`** (auto, ObjectId par défaut) |
| Index | Index (mêmes concepts) |
| Vue | View / vue matérialisée ($merge) |
| Jointure | **`$lookup`** (agrégation) — mais souvent évitée |
| Transaction | Transaction multi-document (existe, mais…) |
| Instance / cluster RAC / AG | **Replica set** / cluster shardé |

## 2. Le grand changement : **schéma flexible + dénormalisation**

En relationnel, on **normalise** (3NF) et on **joint**. En MongoDB, on **modélise
selon les accès** :

- **Embarquer** (embed) les données lues ensemble dans **un seul document** →
  pas de jointure, une seule lecture.
  ```javascript
  // au lieu de 3 tables order/order_lines/customer :
  { _id: 1, customer: {name:"…", city:"…"}, lines: [ {sku:"A", qty:2}, … ] }
  ```
- **Référencer** (comme une FK) seulement quand les données sont volumineuses,
  partagées, ou changent indépendamment → résoudre avec `$lookup` si besoin.
- **Règle** : *« ce qui est lu ensemble est stocké ensemble »*. La bonne
  modélisation vient des **requêtes**, pas de la théorie relationnelle.

⚠️ Piège du DBA relationnel : reproduire son schéma normalisé en collections +
`$lookup` partout → on perd l'intérêt de MongoDB et on souffre.

## 3. Ce qui n'existe PAS (ou différemment)
- **Pas de clés étrangères** ni d'intégrité référentielle imposée par le moteur —
  c'est à l'application (ou à la modélisation embarquée) de la garantir.
- **Pas de schéma imposé** par défaut (mais **JSON Schema validation** dispo pour
  contraindre — recommandé en prod).
- **Pas de SQL** : requêtes en **document** (`find`) + **pipeline d'agrégation**
  (`$match/$group/$lookup/$project…`) pour l'analytique. Voir
  [équivalences](00-onboarding-equivalences-sql.md).

## 4. Transactions : elles existent, mais…
- Transactions **ACID multi-documents** depuis 4.0 (replica set) / 4.2 (shardé).
- **Mais** : elles ont un coût et un timeout ; MongoDB est conçu pour que la
  plupart des opérations soient **atomiques au niveau d'un document** (mise à
  jour d'un document embarqué = atomique). **Modéliser pour éviter** les
  transactions sur les chemins chauds ; les réserver aux cas qui l'exigent.

## 5. Durabilité & cohérence (rassurant pour un DBA)
- **Write concern `majority`** = l'écriture survit à un failover (équivalent d'un
  commit durable répliqué). Posé par défaut par le moteur.
- **Read concern / read preference** = curseur cohérence ↔ latence (cf
  [tuning](guide-mongodb.md) et [HA](guide-mongodb.md)).
- **Journaling** activé (durabilité disque).

## 6. Ce qui se ressemble (bonne nouvelle)
- **Index** : mêmes concepts (composés, couverture, `explain`) — cf
  [tuning](guide-mongodb.md).
- **Réplication** : primaire/secondaires, lag, failover — proche d'un
  Always On / Data Guard / streaming, mais **natif et automatique**.
- **Sauvegarde/PITR** : PBM ≈ pgBackRest/RMAN (snapshot + oplog continu) — cf
  [runbook backup/restore](guide-mongodb.md).
- **Exploitation** : diagnostics via [cookbook mongosh](90-reference-cookbook-mongosh.md).

## 7. Le réflexe à garder
Avant de modéliser : **lister les requêtes** de l'application. Le modèle MongoDB
optimal en découle. Un schéma relationnel copié tel quel est presque toujours le
mauvais choix.
