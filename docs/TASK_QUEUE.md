# MONITOR — file des tâches

## P0 — prérequis propriétaire / opérateur
1. Confirmer le périmètre fonctionnel et le public cible. Les critères actuels de l'issue #1 sont une proposition, pas une approbation finale.
2. Confirmer le domaine canonique et l'hôte de production (ne pas deviner le hostname).
3. Identifier l'application/service Coolify de MONITOR et son dépôt/branche source.
4. Identifier la ressource PostgreSQL de production et fournir une lecture non secrète des migrations, tables, rôles, RLS/grants et métadonnées de sauvegarde/restauration. Ne pas utiliser un autre projet comme substitut.
5. Désigner le dossier Drive maître parmi les dossiers homonymes et confirmer le rattachement du document « System Monitoring & Incident Management ».
6. Si une intégration Supabase est réellement retenue, le propriétaire la configure dans l'interface de secrets du fournisseur; aucun service-role key dans GitHub, Drive ou le chat.

## P1 — implémentation après validation P0
1. Formaliser les sondes HTTP, TCP, DNS et TLS, leurs délais, fréquences et seuils.
2. Construire l'historique des mesures dans PostgreSQL.
3. Dédupliquer les incidents et définir les transitions DOWN / RECOVERED.
4. Ajouter des alertes SMTP avec idempotence, déduplication, journal de livraison et mode no-send.
5. Isoler les clients/tenants côté serveur et tester les refus croisés.
6. Protéger contre SSRF : allowlist de protocoles/hôtes, résolution DNS et revalidation des IP, blocage des adresses privées/link-local/metadata, redirections contrôlées et limites de temps/taille.
7. Fournir pages de statut, preuves de release et health/readiness honnêtes.
8. Prévoir FR/EN/ES, accessibilité et exigences québécoises de confidentialité (Loi 25) après revue.

## P2 — validation et lancement
1. Tests unitaires et intégration sur PostgreSQL jetable; tests de concurrence, déduplication, tenant isolation et SSRF.
2. Vérifier sauvegarde/restauration sur environnement isolé avant toute migration LIVE.
3. Vérifier SMTP TLS et l'expéditeur en mode sans envoi; aucun courriel réel sans autorisation par item.
4. Vérifier routes publiques, TLS, health/readiness et SHA servi depuis un réseau indépendant.
5. Exécuter les tests E2E autorisés, documenter le rollback et obtenir l'acceptation opérateur.
6. Merge/déploiement seulement après revue, checks obligatoires et autorisation explicite.

## Hors périmètre actuel
L'observabilité des exceptions applicatives TAKATAK V1 (reporter client, redaction PII, runbook) est documentée séparément dans `APP_ERROR_OBSERVABILITY_AUDIT.md`. Ne pas la confondre avec le moteur de sondes MONITOR ni modifier takatak-v1 dans cette reprise.
