# MONITOR

**État : NON FINALISÉ — aucun produit applicatif ni déploiement LIVE vérifié.**

MONITOR est le dépôt de préparation d'une plateforme de surveillance multi-tenant. Le périmètre proposé dans [l'issue #1](https://github.com/takatakca/MONITOR/issues/1) comprend les sondes HTTP/TCP/DNS/TLS, l'historique PostgreSQL, la déduplication des incidents, les alertes SMTP, l'isolation des clients, la protection SSRF, les preuves de release/santé et les interfaces FR/EN/ES avec exigences québécoises de confidentialité.

**Aucune implémentation applicative n'est encore présente.** Le dépôt ne contient actuellement qu'un README sur `main`. Le périmètre, le dossier Drive maître, le service Coolify, la base PostgreSQL et le domaine de production doivent être confirmés avant de construire ou déployer.

## Source de vérité
- [État du projet](docs/PROJECT_STATUS.md)
- [File des tâches](docs/TASK_QUEUE.md)
- [Relève agent](docs/AGENT_HANDOFF.md)
- [Gates de déploiement](docs/DEPLOYMENT.md)
- [Audit adjacent d'observabilité applicative](docs/APP_ERROR_OBSERVABILITY_AUDIT.md)
- [Issue #1 — critères de certification LIVE](https://github.com/takatakca/MONITOR/issues/1)

Le sous-périmètre d'observabilité applicative de TAKATAK V1 est distinct des sondes de disponibilité. Il est documenté comme piste d'intégration, pas comme fonctionnalité livrée.

Aucun déploiement, courriel, paiement, migration de production, secret ou changement DNS n'est autorisé par cette documentation.
