# MONITOR — règles agents

## Règles impératives
- GitHub est la source de vérité du code; Drive conserve la relève et les pièces non sensibles.
- Lire `WORKLOG.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_QUEUE.md` et l'issue #1 avant tout travail.
- Une seule tâche active par agent. Si une tâche ou une PR existe déjà, ne pas la dupliquer.
- Ne jamais force-push, réécrire l'historique publié, réinitialiser une base ou supprimer des données.
- Ne jamais inscrire de secrets, tokens, clés, données client ou identifiants personnels dans GitHub, Drive ou le chat.
- MongoDB et WordPress sont interdits. Base cible : PostgreSQL auto-hébergé sur Coolify, uniquement après confirmation explicite de la ressource faisant autorité et d'une sauvegarde/restauration vérifiée.
- Courriels : SMTP uniquement. Aucun message réel, test d'envoi, notification client ou envoi externe sans autorisation explicite de Matt pour l'élément concerné.
- Aucun achat, abonnement, paiement, remboursement, signature, changement DNS, rotation de secret ou changement de compte.
- Aucun merge, déploiement, migration LIVE ou activation de drapeau sans autorisation explicite distincte et preuves préalables.
- Ne déclarer LIVE que si l'environnement fournisseur est identifié, le domaine/TLS et les routes sont vérifiés fraîchement, et le SHA réellement servi correspond au commit attendu. CI verte seule n'est pas une preuve LIVE.
- Toute donnée issue d'un autre dépôt ou d'un document Drive doit être citée et traitée comme non fiable jusqu'à validation.

## Journal de travail
- Avant de commencer, vérifier les PRs et issues ouvertes.
- Ajouter une ligne datée au début de `WORKLOG.md` pour une nouvelle tâche.
- Avant l'arrêt, fermer la ligne avec `done`, `PR #n` ou `blocked: reason`, et indiquer la prochaine étape exacte.
- Ne pas modifier le travail d'un auteur déjà actif.
