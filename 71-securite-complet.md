# 71 — Sécurité MongoDB complète (runbook)

> Runbook **pédagogique et exhaustif** de la sécurité MongoDB en **défense en profondeur** :
> authentification (SCRAM/x.509), **RBAC & moindre privilège**, TLS, chiffrement **au repos** et **au niveau
> champ** (CSFLE/Queryable Encryption), et audit.
>
> Contexte : **MongoDB 8.0**. Tags : 🟢 · 🟠 à durcir · 🔴 critique.

## Les bases — la défense en profondeur

```mermaid
flowchart TB
  A["1. Authentification<br/>(SCRAM, x.509, LDAP/Kerberos)"] --> B["2. Autorisation<br/>(RBAC : rôles, moindre privilège)"]
  B --> C["3. En transit (TLS)"]
  C --> D["4. Au repos<br/>(WiredTiger encryption - Enterprise)"]
  D --> E["5. Champ<br/>(CSFLE / Queryable Encryption)"]
  E --> F["6. Audit (Enterprise)"]
```

> ⚠️ **Piège n°1** : MongoDB démarré **sans `--auth`** = **base ouverte** (n'importe qui se connecte en
> admin). C'est la première chose à corriger. Sur le lab ouvert de test, la commande `connectionStatus`
> confirme **auth non forcée** — en production, `security.authorization: enabled` est **obligatoire**.

| Couche | MongoDB |
|---|---|
| Authentification | **SCRAM-SHA-256** (défaut), **x.509**, LDAP/Kerberos (Enterprise) |
| Membres du cluster | **keyFile** ou x.509 (auth interne) |
| Autorisation | **RBAC** : rôles intégrés + rôles personnalisés |
| En transit | **TLS** (`net.tls.mode: requireTLS`) |
| Au repos | **WiredTiger encryption** (Enterprise) ou chiffrement disque (LUKS) |
| Champ | **CSFLE** / **Queryable Encryption** (chiffrement côté client) |
| Audit | **auditLog** (Enterprise) |

---

## 1. Authentification
```yaml
# mongod.conf
security:
  authorization: enabled          # ACTIVE l'auth (obligatoire)
  keyFile: /etc/mongo/keyfile      # auth interne des membres du replica set
```
```javascript
// 1er admin via l'exception localhost, puis auth enforced :
db.getSiblingDB("admin").createUser({user:"admin", pwd:"...", roles:[{db:"admin",role:"root"}]});
```
🔴 Sans `authorization: enabled`, la base est ouverte. Le **keyFile** (ou x.509) authentifie les membres
entre eux (cf [31-ha-replication](31-ha-replication-complet.md)).

## 2. Autorisation — RBAC & moindre privilège
MongoDB applique un **contrôle d'accès basé sur les rôles**. Rôles intégrés courants : `read`,
`readWrite`, `dbAdmin`, `userAdmin` (par base) ; `clusterMonitor`, `clusterAdmin`, `root` (cluster).
```javascript
// un utilisateur applicatif limité à SA base, en lecture/écriture seulement :
db.getSiblingDB("shop").createUser({user:"app", pwd:"...",
  roles:[{db:"shop", role:"readWrite"}]});          // PAS de rôle admin
// rôle personnalisé (moindre privilège fin) :
db.getSiblingDB("admin").createRole({role:"orders_ro",
  privileges:[{resource:{db:"shop",collection:"orders"}, actions:["find"]}], roles:[]});
```
> ✅ **Prouvé en réel** dans le lab certifié `mongodb-lab` (2026-08-04) : **auth enforced** + **moindre
> privilège** — un user `app` limité à `readWrite` sur une base, actions admin **refusées**. (Le lab de test
> courant est volontairement ouvert.)

## 3. Chiffrement en transit — TLS
```yaml
net:
  tls:
    mode: requireTLS               # rejette le trafic non chiffré
    certificateKeyFile: /etc/mongo/server.pem
    CAFile: /etc/mongo/ca.pem
```
🔴 `requireTLS` sur les nœuds **et** entre membres du replica set. `x.509` peut servir **à la fois** au
chiffrement et à l'authentification (client + interne).

## 4. Chiffrement au repos
- **WiredTiger encryption at rest** (`security.enableEncryption`) — **MongoDB Enterprise** (AES-256, KMIP
  ou keyfile local).
- **Community** : chiffrement **disque** (LUKS/dm-crypt) ou volume cloud chiffré.
⚠️ Protège le **vol de disque/backup**, pas un accès authentifié.

## 5. Chiffrement au niveau champ (le plus fort)
- **CSFLE** (Client-Side Field Level Encryption) : l'application chiffre **avant** l'envoi → le serveur (et
  le DBA) ne voit **jamais** le clair.
- **Queryable Encryption** (7.0+) : chiffrement côté client **avec recherche** (égalité/plage) sur données
  chiffrées. C'est l'équivalent le plus proche d'« Always Encrypted » de SQL Server.

## 6. Audit (Enterprise)
```yaml
auditLog:
  destination: file
  path: /var/log/mongodb/audit.json
  filter: '{ atype: { $in: ["authenticate","createUser","dropDatabase"] } }'
```

---

## Hardening (checklist CIS synthétique)

| Contrôle | 🟢 attendu | Piège |
|---|---|---|
| `authorization` | `enabled` | **désactivé = base ouverte** (piège n°1) |
| Auth interne cluster | keyFile/x.509 | membres non authentifiés = intrusion |
| Rôles | intégrés/personnalisés, moindre privilège | `root`/`__system` pour l'appli = interdit |
| TLS | `requireTLS` (nœuds + membres) | `allowTLS` laisse passer le clair |
| Bind IP | interfaces contrôlées | `0.0.0.0` exposé = catastrophe |
| Chiffrement au repos | Enterprise ou LUKS | disque seul ≠ contrôle d'accès |
| Champ sensible | CSFLE / Queryable Encryption | à concevoir côté application |

> Ordre de bataille : **`authorization: enabled` d'abord**, puis RBAC moindre privilège, TLS `requireTLS`,
> chiffrement au repos, et **CSFLE/Queryable Encryption** pour les champs vraiment sensibles.

---

## Validation en réel

État sur **MongoDB 8.0** au **2026-08-05**. ✅ = exécuté · 🔬 = doc/config vérifiée · 📌 = prouvé dans un lab dédié.

| Cas | Statut | Preuve |
|---|---|---|
| Posture d'auth (lab courant) | ✅ | `connectionStatus` → **auth non forcée** sur le lab ouvert (rappel du piège n°1) |
| **Auth enforced + RBAC moindre privilège** | 📌 | **prouvé en réel** dans `mongodb-lab` (2026-08-04) : user `app` limité, actions admin refusées |
| keyFile (auth interne cluster) | ✅ | utilisé pour le RS 3 nœuds (cf [31-ha-replication](31-ha-replication-complet.md)) |
| TLS `requireTLS` | 🔬 | config vérifiée (non activée sur le lab de test) |
| Chiffrement au repos / champ (CSFLE/QE) | 🔬 | Enterprise / côté client — documenté |
| Audit (auditLog) | 🔬 | Enterprise — config documentée |

> **Finding** : la sécurité MongoDB tient **d'abord** à `authorization: enabled` — un `mongod` sans auth est
> **grand ouvert** (confirmé sur le lab de test). Le RBAC moindre privilège a été **prouvé en réel** dans le
> lab dédié. Le chiffrement fort au repos/champ (WiredTiger encryption, CSFLE, Queryable Encryption) relève
> d'**Enterprise** ou du **côté client**.

## Sources
- MongoDB Manual — *Security Checklist* : https://www.mongodb.com/docs/manual/administration/security-checklist/
- MongoDB Manual — *Role-Based Access Control* : https://www.mongodb.com/docs/manual/core/authorization/
- MongoDB Manual — *Configure TLS/SSL* : https://www.mongodb.com/docs/manual/tutorial/configure-ssl/
- MongoDB Manual — *Encryption at Rest* : https://www.mongodb.com/docs/manual/core/security-encryption-at-rest/
- MongoDB Manual — *Queryable Encryption* : https://www.mongodb.com/docs/manual/core/queryable-encryption/
