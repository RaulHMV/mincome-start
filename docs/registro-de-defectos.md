# 🐞 Registro de defectos · Mincome

[⬅️ Volver al README](../README.md#-entrega-final-evidencia-por-criterio) · [Plan de pruebas](plan-de-pruebas.md)

## Cómo se gestiona un defecto

1. **Se detecta**: en CI (una prueba en rojo), en la prueba de humo de un despliegue, en una revisión de código o en una prueba manual.
2. **Se registra**: ticket de tipo **Bug** en Jira, con lo esperado y lo obtenido ([tipos de ticket](../CONTRIBUTING.md#tipos-de-ticket)).
3. **Se corrige** en su propia rama, con un commit de tipo `fix` ([Conventional Commits](../CONTRIBUTING.md#-commits)). Si se puede reproducir con una prueba, la prueba va en el mismo cambio para que no regrese.
4. **Se cierra** cuando el PR se fusiona con los checks en verde y, si era de despliegue, cuando el siguiente despliegue pasa su prueba de humo.

**Severidad:**

| Severidad | Criterio |
|---|---|
| **Alta** | Bloquea un flujo principal, pone en riesgo el dinero o los datos del usuario, o impide desplegar |
| **Media** | Falla una función o un despliegue, pero hay forma de seguir o se detecta antes de afectar a usuarios |
| **Baja** | Detalle que no cambia el resultado para el usuario |

## Defectos

| ID | Fecha | Componente | Defecto | Severidad | Corrección | Estado |
|---|---|---|---|---|---|---|
| BUG-01 | 2026-11-19 | Backend · idempotencia | El almacén de `Idempotency-Key` no funcionaba con TypeORM 1.x: un reintento podía no repetir la respuesta guardada | Alta | [`972e66d8`](https://github.com/RaulHMV/mincome-backend/commit/972e66d8) | ✅ Cerrado |
| BUG-02 | 2026-11-24 | Backend · transacciones | La categoría se validaba fuera de la transacción de la base de datos | Media | [`dc504dd6`](https://github.com/RaulHMV/mincome-backend/commit/dc504dd6) | ✅ Cerrado |
| BUG-03 | 2026-11-24 | Backend · monitoreo | Sin llaves configuradas, la app mandaba llaves falsas a NestJS Observe | Baja | [`e22efbf7`](https://github.com/RaulHMV/mincome-backend/commit/e22efbf7) | ✅ Cerrado |
| BUG-04 | 2026-11-26 | Backend · apartados | Con altas simultáneas se podía pasar el tope de 10 apartados | Media | [`3325ce73`](https://github.com/RaulHMV/mincome-backend/commit/3325ce73) | ✅ Cerrado |
| BUG-05 | 2026-11-26 | Backend · API | Un JSON mal formado no respondía 422 como pide el contrato | Baja | [`78fefc47`](https://github.com/RaulHMV/mincome-backend/commit/78fefc47) | ✅ Cerrado |
| BUG-06 | 2026-11-26 | Backend · despliegue | No se podía desplegar en us-east-2; faltaban el trigger de confirmación de Cognito y el CORS | Alta | [`87413434`](https://github.com/RaulHMV/mincome-backend/commit/87413434) | ✅ Cerrado |
| BUG-07 | 2026-11-26 | IA · despliegue | El despliegue fallaba con parámetros vacíos | Media | [`a845cd5`](https://github.com/RaulHMV/mincome-ai-wrapper/commit/a845cd5) | ✅ Cerrado |
| BUG-08 | 2026-12-04 | IA · secretos | Una llave nueva de OpenAI no llegaba a la Lambda | Media | [`a029bfa`](https://github.com/RaulHMV/mincome-ai-wrapper/commit/a029bfa) | ✅ Cerrado |
| BUG-09 | 2026-12-04 | IA · secretos | La Lambda no leía la llave de OpenAI de Secrets Manager al arrancar: el chat no respondía | Alta | [`71a29bd`](https://github.com/RaulHMV/mincome-ai-wrapper/commit/71a29bd) | ✅ Cerrado |
| BUG-10 | 2026-12-09 | IA · autenticación | El wrapper rechazaba el ID token de Cognito que manda el front | Alta | [`6ccfedf`](https://github.com/RaulHMV/mincome-ai-wrapper/commit/6ccfedf) | ✅ Cerrado |
| BUG-11 | 2026-12-11 | Infraestructura | Un parámetro de SSM chocaba con uno que había dejado el despliegue anterior | Media | [`9b6c040d`](https://github.com/RaulHMV/mincome-backend/commit/9b6c040d) | ✅ Cerrado |
| BUG-12 | 2026-12-11 | Backend · despliegue | La prueba de humo leía la URL del API en el mismo paso que la publicaba y la veía vacía. Lo detectó la propia prueba de humo, que regresó el alias a la versión anterior: ningún usuario lo vio | Media | [`ef8d8efd`](https://github.com/RaulHMV/mincome-backend/commit/ef8d8efd) | ✅ Cerrado |
| BUG-13 | 2026-12-11 | Infraestructura · CORS | El API no permitía el origen `http://localhost:5173`, donde corre el front en desarrollo. Se detectó con una petición de *preflight* | Media | [`541f7f70`](https://github.com/RaulHMV/mincome-backend/commit/541f7f70) | ✅ Cerrado |
| BUG-14 | 2026-12-11 | Infraestructura · CloudFront | La página raíz podía quedar en caché hasta un día después de desplegar. Se detectó en revisión, antes del primer despliegue del front | Media | [`85ddf58f`](https://github.com/RaulHMV/mincome-backend/commit/85ddf58f) | ✅ Cerrado |

**Resumen:** 14 defectos registrados, 14 cerrados: 5 de severidad alta, 7 media y 2 baja.
