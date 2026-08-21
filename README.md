# MongoDB — savoir DBA (documentation publique)

Une base de connaissances **MongoDB** professionnelle et pédagogique : comprendre le moteur, l'exploiter et
le **prouver**. Chaque affirmation non triviale renvoie à la **documentation officielle MongoDB** ; les
runbooks « complet » se terminent par une section **validation testée en réel**.

> Documentation indépendante, non affiliée à MongoDB, Inc. Version de référence : **MongoDB 8.0**. Vérifiez
> toujours le comportement sur votre version avant de l'appliquer en production.

## Par où commencer

| | Document |
|---|---|
| ⭐ **Commencer ici** — le guide complet (concepts → exploitation) | [Guide technique MongoDB](guide-mongodb.md) |
| Pour un DBA relationnel | [Onboarding DBA Oracle/SQL/PostgreSQL](00-onboarding-pour-dba-relationnel.md) · [Équivalences SQL ↔ MongoDB](00-onboarding-equivalences-sql.md) |

## Les runbooks (approfondir, testés en réel)

| Thème | Runbook |
|---|---|
| Haute disponibilité & réplication | [HA & réplication complet](31-ha-replication-complet.md) |
| Performance & index | [Tuning & performance](61-tuning-performance-complet.md) |
| Sécurité (défense en profondeur) | [Sécurité complet](71-securite-complet.md) |
| Supervision & observabilité | [Supervision complet](81-supervision-complet.md) |

> **Sauvegarde & PITR** sont traités dans le [Guide technique](guide-mongodb.md#4-sauvegarde-restauration--pitr).

## Référence

- [Cookbook `mongosh`](90-reference-cookbook-mongosh.md) — recettes prêtes à copier pour diagnostiquer

---

Les mentions *« observé en lab »* proviennent de tests reproductibles sur un replica set MongoDB 8.0 à
3 nœuds ; elles illustrent un comportement documenté et ne constituent pas un engagement de performance.
