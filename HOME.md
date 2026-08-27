# Wiki — Requêtage d'API

Bienvenue sur le wiki de ce dépôt. Les articles de référence ci-dessous complètent les notebooks et les exercices pratiques du projet.

## Articles disponibles

| # | Article | Description |
|---|---------|-------------|
| 01 | [API Guide](01_API_GUIDE.md) | Guide complet sur le requêtage d'API avec `requests` : méthodes HTTP, codes erreurs, authentification, pagination, rate limiting |
| 02 | [Comparatif des modules HTTP](02_COMPARATIF_MODULES_HTTP.md) | Différences entre `requests`, `httpx`, `aiohttp`, `urllib` et `urllib3` — lequel choisir selon le besoin |
| 03 | [curl](03_CURL.md) | Requêter une API depuis le terminal — syntaxe, options, authentification, et traduction curl → Python |
| 04 | [Secrets et configuration](04_SECRETS_CONFIGURATION.md) | Gestion des secrets (`.env`, `python-dotenv`, `pydantic-settings`), protection des clés API, bonnes pratiques |
| 05 | [Ressources utiles](05_RESSOURCES.md) | Sites de cours, fiches de référence et outils (Postman) pour approfondir HTTP et le requêtage d'API |

## Comment naviguer

- Chaque article est numéroté pour indiquer un ordre de lecture logique
- Le guide API (01) couvre les bases — c'est le point de départ recommandé
- Le comparatif (02) aide à choisir le bon outil une fois les bases acquises

## Contribuer au wiki

Il est possible de proposer de nouveaux articles via une pull request. Créer un fichier numéroté en majuscules dans `docs/` (ex. `03_MON_SUJET.md`) et l'ajouter à la table ci-dessus.
