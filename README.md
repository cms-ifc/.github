# cms-ifc/.github

Repo org-level. Aloja los reusable workflows de GitHub Actions y los defaults
org-wide (profile README, issue templates) de la organización
[@cms-ifc](https://github.com/cms-ifc).

## Por qué existe este repo

GitHub trata de forma especial un repo llamado `.github` a nivel organización:
todo lo que esté en `.github/workflows/` aquí es invocable como **reusable
workflow** desde cualquier otro repo de la org, sin toggles de acceso por repo.
Existe para no duplicar lógica de CI entre `cms-ifc/api`, `cms-ifc/web` y demás.

## Reusable workflows

Todavía no hay workflows. Cuando se monte el pipeline de CI/CD, seguirán el
patrón de [`bubalatam/.github`](https://github.com/bubalatam/.github):
un workflow reutilizable por etapa (`deploy-service-staging.yml`,
`deploy-service-production.yml`) parametrizado por `service` (`api` | `web`).
