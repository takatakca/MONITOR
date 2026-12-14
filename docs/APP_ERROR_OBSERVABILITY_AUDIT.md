# Audit adjacent — observabilité des erreurs applicatives TAKATAK V1

Date de la lecture source : 14 décembre 2026. Référence : commentaire sur [MONITOR issue #1](https://github.com/takatakca/MONITOR/issues/1#issuecomment-7691552858). Dépôt inspecté : `takatakca/takatak-v1`, main observé `d807861abd15748d081d37f6f33cae568382ae65`.

**Ce document est un constat de lecture seule; il ne transfère pas la propriété de takatak-v1 à MONITOR et n'autorise aucune modification de ce dépôt.**

## Constatations
- `src/instrumentation.ts` écrit un événement JSON console via `onRequestError`, mais `register()` est vide et aucun collecteur externe n'est configuré ici.
- Les boundaries `global-error.tsx`, `dashboard/error.tsx` et `dashboard/admin/error.tsx` affichent un fallback et un digest, sans reporter client. Le texte « logged safely » n'est donc pas garanti pour les erreurs purement client.
- Le redactor partagé masque certaines formes de credentials/OAuth et retire query/hash, mais ne masque pas généralement emails, téléphones, noms ou segments dynamiques.
- Des chemins journalisent encore des messages/objets Error bruts : Food Hub auth, webhook-utils, activity et auth callback.
- `toSafeError` existe sans appelant trouvé. Aucun Sentry/Pino/Winston/Datadog/OpenTelemetry/Bugsnag/Rollbar n'a été trouvé dans les dépendances inspectées.
- Le worker existant décrit dans `ops/monitoring/README.md` mesure la disponibilité publique; il ne collecte pas les exceptions applicatives. Les variables SMTP de l'exemple sont vides et la livraison réelle n'est pas prouvée.
- Le workflow CI actuel inclut les tests OAuth access-log et monitoring; ces tests ne prouvent pas la redaction générale PII ni le reporting client.
- Aucun runbook dédié aux incidents d'erreurs applicatives n'a été trouvé.

## Pistes non exécutées
1. Définir un contrat d'événement structuré (request/correlation ID, release SHA, route template, stage, severity, timestamp) sans corps, headers, cookies, tokens ou identifiants utilisateur.
2. Ajouter un reporter client aux boundaries avec digest/corrélation, échantillonnage et revue de confidentialité; corriger le texte de fallback pour refléter la capture réelle.
3. Étendre redaction et tests aux PII, segments dynamiques, erreurs provider, erreurs imbriquées et handlers fatals.
4. Vérifier routage des alertes, SMTP, déduplication, rétention et watchdog indépendant; distinguer télémétrie d'exceptions et sondes de disponibilité.
5. Rédiger un runbook de sévérité, triage, corrélation, escalade, confinement, expurgation, rétention et post-incident.

Aucun code, test, workflow, configuration, secret, courriel, merge ou déploiement n'a été modifié dans le cadre de cet audit.
