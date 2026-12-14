# MONITOR — état et procédure de déploiement

**Aucun déploiement configuré ou vérifié.**

## État constaté
- Aucun hostname canonique ou URL d'application identifié.
- Aucun service/app Coolify identifié.
- Aucun PostgreSQL de production identifié; aucune migration, table, RLS, grant, sauvegarde ou restauration vérifiée.
- Aucun workflow GitHub Actions ou statut de commit initial.
- Aucune preuve HTTP/TLS, route health/readiness ou SHA servi.

## Préconditions avant une release
1. Confirmation propriétaire du hostname canonique, de l'application Coolify et de la ressource PostgreSQL.
2. Inventaire non secret du dépôt/source/branche de production et des paramètres de déploiement.
3. Sauvegarde réelle et restauration vérifiée dans un environnement isolé.
4. Tests unitaires/intégration et sécurité sur PostgreSQL jetable.
5. Variables et secrets configurés par l'opérateur dans l'interface du fournisseur; ne jamais les copier dans GitHub ou Drive.
6. SMTP TLS vérifié en mode no-send; aucun envoi réel sans approbation distincte.
7. Revue indépendante, checks obligatoires et autorisation explicite de merge/déploiement.

## Preuve LIVE minimale
- GET/TLS du domaine canonique depuis un réseau indépendant.
- Racine, health, readiness et parcours de lecture publique vérifiés.
- SHA du commit réellement servi obtenu depuis le runtime et égal au commit déployé.
- Logs runtime et état PostgreSQL/tenant vérifiés en lecture seule.
- Backup/restore, RLS/grants, alertes, rollback et tests E2E attestés.
- Aucune CI verte, preview Ready ou statut fournisseur isolé ne suffit à déclarer LIVE.

Jusqu'à obtention de ces preuves : **NO-GO / NOT LIVE**.
