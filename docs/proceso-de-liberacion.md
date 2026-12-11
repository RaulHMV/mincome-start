# 🚀 Proceso de liberación · Mincome

[⬅️ Volver al README](../README.md#-entrega-final-evidencia-por-criterio) · Versionado: [`CONTRIBUTING.md`](../CONTRIBUTING.md#-versionado)

## Versionado

- **SemVer** (`MAJOR.MINOR.PATCH`), con tags anotados `vX.Y.Z` en `main` y su GitHub Release.
- Cada repositorio de código anota sus cambios en `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)), en la sección **Sin publicar**. Al liberar, esa sección se convierte en la versión con su fecha. Ejemplo: [`CHANGELOG.md` del backend](https://github.com/RaulHMV/mincome-backend/blob/main/CHANGELOG.md).
- La app Android usa `versionName` = versión de la web y `versionCode` = número de corrida del workflow, que siempre sube. Así cada APK se instala encima del anterior.

## Qué se despliega y cómo

Todo corre en GitHub Actions y entra a AWS por OIDC, sin llaves guardadas. La infraestructura es Terraform; los workflows de despliegue solo suben código.

| Orden | Qué | Workflow | Cuándo corre | Qué hace |
|:-:|---|---|---|---|
| 1 | Infraestructura | `Infra` (mincome-backend) | Al fusionar cambios de `terraform/` a `main`, o a mano | `terraform plan` y `apply`: red, base de datos, Cognito, Lambdas, API Gateway, S3 + CloudFront, alarmas |
| 2 | Backend | `Deploy` (mincome-backend) | A mano | Construye el paquete, **publica una versión nueva** de la Lambda, **corre las migraciones** con esa versión, mueve el alias `live` y prueba `/health`. Si la prueba falla, `live` regresa solo a la versión anterior |
| 3 | Asistente de IA | `Deploy` (mincome-ai-wrapper) | Al fusionar a `main`, o a mano | Publica una versión, la prueba con una invocación real y solo entonces mueve `live` |
| 4 | Web y app Android | `Deploy` (mincome-frontend) | Al fusionar a `main`, o a mano | Construye la web con la URL del API y los ids de Cognito, la sube a S3, invalida CloudFront, prueba la URL; arma el APK, lo firma y lo publica |

Mientras corren las migraciones, la versión anterior sigue atendiendo. Por eso cada migración debe funcionar también con el código anterior: primero se agrega lo nuevo y lo viejo se quita en otra versión.

## Checklist de liberación

- [ ] Todos los PR de la versión fusionados a `main` con los checks en verde (lint, tipos, pruebas unitarias e integración).
- [ ] Los casos de [casos-de-prueba.md](casos-de-prueba.md) en ✅ y sin defectos abiertos de severidad alta en el [registro](registro-de-defectos.md).
- [ ] `CHANGELOG.md`: la sección **Sin publicar** pasa a la versión nueva con su fecha.
- [ ] El campo `version` de cada `package.json` coincide con la versión.
- [ ] Desplegar en el orden de la tabla: Infra → Deploy del backend → Deploy de la IA → Deploy del front.
- [ ] Revisar que pasaron las pruebas de humo y abrir la web, iniciar sesión y descargar el APK.
- [ ] Crear el tag y el GitHub Release con las notas del CHANGELOG:

```bash
git switch main && git pull
git tag -a v1.0.0 -m "v1.0.0 · Entrega final del MVP"
git push origin v1.0.0
gh release create v1.0.0 --title "v1.0.0" --notes-file <notas del CHANGELOG>
```

## Cómo regresar a la versión anterior

| Qué | Cómo | Tiempo |
|---|---|---|
| Backend o IA | Mover el alias `live` a la versión anterior: `aws lambda update-alias --function-name mincome-backend --name live --function-version <N>` (o `mincome-ai-wrapper`). El backend lo hace solo si falla su prueba de humo | Segundos |
| Web y APK | Revertir el commit en `main` con un PR (`git revert`). Al fusionarlo se despliega la versión anterior | Minutos |
| Infraestructura | Revertir el cambio de `terraform/` con un PR y volver a correr `Infra` | Minutos |
| Base de datos | Una migración nueva que deshaga el cambio. Una migración ya fusionada nunca se edita | Según el cambio |
