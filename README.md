# cms-ifc/.github

Repo org-level. Aloja los reusable workflows de GitHub Actions y los defaults
org-wide (profile README, issue templates) de la organización
[@cms-ifc](https://github.com/cms-ifc).

## Por qué existe este repo

GitHub trata de forma especial un repo llamado `.github` a nivel organización:
todo lo que esté en `.github/workflows/` aquí es invocable como **reusable
workflow** desde cualquier otro repo de la org, sin toggles de acceso por repo.
Existe para no duplicar lógica de CI entre `cms-ifc/api`, `cms-ifc/web` y demás.

> Este repositorio es **público**. Nada de lo que se versiona aquí puede
> contener identificadores de infraestructura: ni id de cuenta AWS, ni ARN, ni
> id de instancia EC2, ni IP, ni hostname. Todo eso entra en tiempo de
> ejecución vía `secrets.*` y `vars.*` de los repos que invocan.

## Reusable workflows

Adaptados del pipeline de [`bubalatam/.github`](https://github.com/bubalatam/.github),
generalizando lo que allí estaba cableado a un solo producto.

| Workflow                        | Qué hace                                                                                                                          | Quién lo invoca                | Disparador del caller           |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------- |
| `deploy-service-staging.yml`    | Build de la imagen, push a ECR con tag inmutable `staging-<sha>`, migraciones opcionales, despliegue por SSM y sondeo de salud.      | `cms-ifc/api`, `cms-ifc/web`   | `push` a la rama de staging     |
| `deploy-service-production.yml` | Lo mismo con tag `production-<sha>`, contra el entorno `production` de GitHub, que exige revisión manual antes de tocar el servidor. | `cms-ifc/api`, `cms-ifc/web`   | `workflow_dispatch`             |

Ambos están parametrizados por `service` (`api` | `web`), que por convención
determina el repositorio ECR (`trackandtrace/<service>`), el servicio de compose
(`<entorno>-<service>`), el nombre del contenedor
(`trackandtrace_<entorno>_<service>`) y la variable del archivo de entorno
(`API_IMAGE` | `WEB_IMAGE`). En el host todo cuelga de `/opt/trackandtrace/`.

### Entradas

| Entrada                        | Requerida | Por defecto                        | Para qué                                                              |
| ------------------------------ | --------- | ---------------------------------- | --------------------------------------------------------------------- |
| `service`                      | sí        | —                                  | `api` o `web`; de aquí sale toda la convención de nombres.             |
| `dockerfile`                   | sí        | —                                  | Ruta del Dockerfile en el repo que invoca.                             |
| `build-context`                | no        | `.`                                | Contexto de build.                                                     |
| `build-args`                   | no        | `""`                               | Pares `KEY=VALUE` separados por saltos de línea.                       |
| `run-migrations`               | no        | `false`                            | Aplica el bundle de EF Core antes de levantar. Solo para `api`.        |
| `migration-db-container`       | no        | `trackandtrace_<entorno>_db`       | Contenedor de Postgres cuyo network namespace comparte el bundle.      |
| `migration-db-password-secret` | no        | `TrackAndTrace-<Entorno>-Db-Password` | Secreto de AWS Secrets Manager que se lee **desde el EC2**.         |
| `migration-conn-template`      | no        | cadena con `{password}`            | Plantilla de conexión; el placeholder se sustituye en el host.         |
| `aws-region`                   | no        | `vars.AWS_REGION`                  | Override puntual de la región.                                         |
| `ecr-registry`                 | no        | `vars.ECR_REGISTRY` → login de ECR | Override puntual del host del registro.                                |

### Secretos y variables que debe tener el repo que invoca

| Nombre                                              | Tipo     | Obligatorio | Notas                                                              |
| --------------------------------------------------- | -------- | ----------- | ------------------------------------------------------------------ |
| `AWS_ROLE_ARN`                                      | secreto  | sí          | Rol asumido por OIDC. Es secreto porque el ARN lleva la cuenta.    |
| `NUGET_GITHUB_TOKEN`                                | secreto  | solo `api`  | Feed privado de paquetes durante el build.                         |
| `SLACK_WEBHOOK_URL`                                 | secreto  | no          | Sin él, el job de notificación se salta a sí mismo.                |
| `AWS_REGION`                                        | variable | sí          | Sin ella los workflows fallan con un error explícito.              |
| `EC2_INSTANCE_ID_STAGING` / `..._PRODUCTION`        | variable | sí          | La instancia destino de cada entorno.                              |
| `ECR_REGISTRY`                                      | variable | no          | Si falta, se deduce de la cuenta que el OIDC acaba de asumir.      |
| `DEPLOY_BUCKET`                                     | variable | no          | Bucket donde se replica el registro de despliegues.                |

Las políticas IAM que hacen falta del lado de AWS son plantillas en
[`cms-ifc/infra`](https://github.com/cms-ifc/infra), en `aws/iam-policies/`.

### Ejemplo de caller

En `cms-ifc/api`, archivo `.github/workflows/deploy-staging.yml`:

```yaml
name: Deploy staging

on:
  push:
    branches: [staging]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    uses: cms-ifc/.github/.github/workflows/deploy-service-staging.yml@main
    with:
      service: api
      dockerfile: src/Api/Dockerfile
      run-migrations: true
    secrets:
      AWS_ROLE_ARN: ${{ secrets.AWS_ROLE_ARN }}
      NUGET_GITHUB_TOKEN: ${{ secrets.NUGET_GITHUB_TOKEN }}
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

El de `cms-ifc/web` es idéntico cambiando `service: web`, `dockerfile:
Dockerfile` y quitando `run-migrations` y el token de NuGet. Para producción se
invoca `deploy-service-production.yml@main` desde un `workflow_dispatch`.

`permissions: id-token: write` no es opcional: sin eso no hay token OIDC y el
`sts:AssumeRoleWithWebIdentity` falla.

## Trabajo futuro

- **Orquestador de despliegue atómico.** El pipeline de origen tiene un
  `orchestrator-staging.yml` que coordina el despliegue conjunto de api y web
  para que no queden versiones incompatibles entre sí durante unos minutos. No
  se porta todavía: el problema solo aparece cuando ambos servicios están en
  producción y acoplados por contrato. Cuando llegue ese momento, se adapta.
- **Verificación de la imagen activa.** El sondeo de salud confirma que el
  contenedor está vivo, no que esté corriendo exactamente la imagen recién
  publicada. Queda un `TODO` en ambos workflows.
