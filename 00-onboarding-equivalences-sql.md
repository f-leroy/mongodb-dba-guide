# Équivalences SQL ↔ MongoDB

> 📘 Socle conceptuel complet et vérifié : [**Guide technique MongoDB**](guide-mongodb.md)
> (§8 « Équivalences relationnel → MongoDB »).


Table de correspondance pour traduire un réflexe SQL en `mongosh`. Collection
d'exemple : `orders`.

## Lecture (SELECT)

| SQL | MongoDB |
|---|---|
| `SELECT * FROM orders` | `db.orders.find()` |
| `SELECT a, b FROM orders` | `db.orders.find({}, { a: 1, b: 1, _id: 0 })` |
| `WHERE status = 'paid'` | `db.orders.find({ status: "paid" })` |
| `WHERE qty > 10` | `db.orders.find({ qty: { $gt: 10 } })` |
| `WHERE status='paid' AND qty>10` | `db.orders.find({ status:"paid", qty:{$gt:10} })` |
| `WHERE status='a' OR status='b'` | `db.orders.find({ status: { $in: ["a","b"] } })` |
| `WHERE name LIKE 'A%'` | `db.orders.find({ name: /^A/ })` |
| `ORDER BY ts DESC` | `.sort({ ts: -1 })` |
| `LIMIT 10` | `.limit(10)` |
| `OFFSET 20` | `.skip(20)` |
| `SELECT COUNT(*)` | `db.orders.countDocuments({})` |
| `SELECT DISTINCT region` | `db.orders.distinct("region")` |

## Écriture

| SQL | MongoDB |
|---|---|
| `INSERT INTO orders VALUES (…)` | `db.orders.insertOne({ … })` / `insertMany([…])` |
| `UPDATE orders SET status='x' WHERE id=1` | `db.orders.updateOne({_id:1}, {$set:{status:"x"}})` |
| `UPDATE … (plusieurs lignes)` | `db.orders.updateMany({…}, {$set:{…}})` |
| `UPDATE … SET n = n + 1` | `db.orders.updateOne({…}, {$inc:{n:1}})` |
| `DELETE FROM orders WHERE id=1` | `db.orders.deleteOne({_id:1})` |
| `DELETE … (plusieurs)` | `db.orders.deleteMany({…})` |
| `MERGE / UPSERT` | `db.orders.updateOne({…}, {$set:{…}}, {upsert:true})` |

## Agrégation (GROUP BY, JOIN, HAVING)

| SQL | MongoDB (pipeline) |
|---|---|
| `GROUP BY region` | `{ $group: { _id: "$region", … } }` |
| `SUM(qty)` | `{ $group: { _id:"$region", total:{$sum:"$qty"} } }` |
| `WHERE … GROUP BY … HAVING …` | `{$match:…}, {$group:…}, {$match:… (having)}` |
| `JOIN customers c ON …` | `{ $lookup: { from:"customers", localField:"cid", foreignField:"_id", as:"cust" } }` |
| `ORDER BY … (après group)` | `{ $sort: { total: -1 } }` |

Exemple complet — *total payé par région, top 3* :
```javascript
db.orders.aggregate([
  { $match:  { status: "paid" } },
  { $group:  { _id: "$region", total: { $sum: "$amount" } } },
  { $sort:   { total: -1 } },
  { $limit:  3 }
])
```

## Schéma / DDL

| SQL | MongoDB |
|---|---|
| `CREATE TABLE` | implicite (la collection naît au 1er insert) ; ou `db.createCollection()` |
| `CREATE INDEX ix ON orders(status)` | `db.orders.createIndex({ status: 1 })` |
| `CREATE UNIQUE INDEX` | `db.orders.createIndex({ email: 1 }, { unique: true })` |
| `DROP TABLE orders` | `db.orders.drop()` |
| `TRUNCATE orders` | `db.orders.deleteMany({})` |
| `ALTER TABLE … ADD COLUMN` | pas nécessaire (schéma flexible) ; `updateMany({}, {$set:{…}})` pour remplir |
| contrainte CHECK / schéma | **JSON Schema validation** (`validator` sur la collection) |

## Administration

| SQL / relationnel | MongoDB |
|---|---|
| `SHOW DATABASES` | `show dbs` |
| `USE db` | `use db` |
| `SHOW TABLES` | `show collections` |
| `EXPLAIN` | `db.orders.find({…}).explain("executionStats")` |
| `GRANT … TO user` | `db.grantRolesToUser("app", [{db:"appdb", role:"readWrite"}])` |
| `pg_stat_activity` / `v$session` | `db.currentOp()` |

> Le pipeline d'agrégation est **la** brique analytique de MongoDB : tout ce qui
> était `GROUP BY`/`JOIN`/fonctions fenêtre en SQL se fait avec des stages
> (`$match/$group/$lookup/$project/$unwind/$facet…`).
