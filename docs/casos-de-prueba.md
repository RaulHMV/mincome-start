# ✅ Casos de prueba · Mincome

[⬅️ Volver al README](../README.md#-entrega-final-evidencia-por-criterio) · [Plan de pruebas](plan-de-pruebas.md)

Cada caso está automatizado. "Resultado obtenido" es el de la última ejecución:

- **CI-B**: [CI del backend, corrida 48885712070](https://github.com/RaulHMV/mincome-backend/actions/runs/48885712070) (11 dic 2026): 118 unitarias, 163 de integración y 8 del paquete, todas en verde.
- **W**: pruebas del wrapper de IA, 61 en verde (11 dic 2026).
- **D**: pruebas de humo de los despliegues: [backend](https://github.com/RaulHMV/mincome-backend/actions/runs/48871319596), [IA](https://github.com/RaulHMV/mincome-ai-wrapper/actions/runs/48885805284) y [web y APK](https://github.com/RaulHMV/mincome-frontend/actions/runs/48888056378) (11 dic 2026).

En la columna Archivo: `auth`, `cards`, `failure`, etc. son `test/<nombre>.e2e-spec.ts` de [mincome-backend](https://github.com/RaulHMV/mincome-backend/tree/main/test).

## Autenticación y acceso (RF1)

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Archivo |
|---|---|---|---|---|---|---|
| CP-01 | Salud sin token | API arriba | `GET /api/v1/health` sin `Authorization` | 200 `{"status":"ok"}` | ✅ CI-B, D | `auth` |
| CP-02 | Petición sin token | — | `GET /api/v1/me` sin token | 401 con `{ error: { code: "unauthenticated" } }` | ✅ CI-B | `auth` |
| CP-03 | Token de otra firma o vencido | — | Mandar un token firmado con otra llave y uno vencido | 401 en ambos | ✅ CI-B | `auth` |
| CP-04 | Token de otra app | Token válido de otro app client | `GET /me` | 401 | ✅ CI-B | `auth` |
| CP-05 | Primer acceso crea al usuario | Usuario nuevo en Cognito | `GET /me` | Usuario con plan normal y cuenta "Efectivo" en 0; no se duplica en llamadas siguientes | ✅ CI-B | `auth` |
| CP-06 | Plan desde el grupo de Cognito | Usuario en el grupo `premium` | `GET /me` | Plan premium y `usuarios.plan_id` sincronizado | ✅ CI-B | `auth` |
| CP-07 | Validación del perfil | Sesión iniciada | `PATCH /me` con datos inválidos | 422 con un error por campo | ✅ CI-B | `auth` |
| CP-08 | Trigger de confirmación de Cognito | Cuenta confirmada | Evento *Post confirmation* a la Lambda | Crea al usuario y regresa el evento | ✅ CI-B | `lambda` |

## Seguridad

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Archivo |
|---|---|---|---|---|---|---|
| CP-09 | Tokens falsificados | — | Token con `alg: none`, payload alterado y firma de otra llave con el mismo `kid` | Todos rechazados | ✅ CI-B | `failure` |
| CP-10 | Usuario desactivado | Token vigente de un usuario desactivado | Cualquier petición | Rechazada | ✅ CI-B | `failure` |
| CP-11 | Inyección SQL | Sesión iniciada | `'; DROP TABLE…` en búsquedas e ids | Se trata como texto; nada se ejecuta | ✅ CI-B | `failure` |
| CP-12 | Entradas hostiles | Sesión iniciada | JSON mal formado, cuerpo enorme, montos como texto, fechas imposibles | Error con la forma del contrato, nunca un 500 | ✅ CI-B | `failure` |
| CP-13 | Datos de tarjeta prohibidos (RNF3) | Sesión iniciada | Alta de tarjeta con CVV, NIP o número completo | 422; nada se guarda | ✅ CI-B | `cards`, `failure` |
| CP-14 | Recurso de otro usuario | Dos usuarios | Usuario B pide, edita o borra una transacción de A | 404, como si no existiera | ✅ CI-B | `transactions` |
| CP-15 | Rutas internas | — | Llamar `/internal/*` sin la credencial del wrapper | 403 | ✅ CI-B | `conversations` |
| CP-16 | Claims de API Gateway | Evento de Lambda | Claims de otro pool o de otro app client | Rechazados | ✅ CI-B | `lambda` |

## Dinero, presupuestos y tarjetas (RF2, RF3, RF6, RF9)

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Archivo |
|---|---|---|---|---|---|---|
| CP-17 | Gasto mayor al saldo | Cuenta con saldo | `POST /transactions` por más del saldo | 409 `insufficient_funds` | ✅ CI-B | `transactions` |
| CP-18 | Alerta de presupuesto | Presupuesto con umbral de 80 % | Gasto que cruza el 80 % | Solo ese gasto guarda la alerta | ✅ CI-B | `transactions` |
| CP-19 | Simular sin guardar | Sesión iniciada | `POST /transactions?dryRun=true` | Calcula el resultado sin guardar | ✅ CI-B | `transactions` |
| CP-20 | Pago de tarjeta idempotente | Tarjeta de crédito con deuda | Dos veces el mismo pago con la misma `Idempotency-Key` | Se paga una sola vez; el reintento repite la respuesta | ✅ CI-B | `cards` |
| CP-21 | Gastos simultáneos | Saldo para uno solo de dos gastos | Mandar los dos al mismo tiempo | Entra solo uno | ✅ CI-B | `failure` |
| CP-22 | Doble tap | — | Dos peticiones iguales al mismo tiempo con la misma llave | Un solo gasto | ✅ CI-B | `failure` |

## Apartados, recurrentes, calendario y búsqueda (RF4, RF5, RF8, RF10)

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Archivo |
|---|---|---|---|---|---|---|
| CP-23 | Tope de apartados | 10 apartados activos | Crear otro, incluso 12 a la vez | Quedan exactamente 10 | ✅ CI-B | `pockets`, `failure` |
| CP-24 | Retiro mayor al apartado | Apartado con saldo | Retirar más de lo que tiene | Rechazado | ✅ CI-B | `pockets` |
| CP-25 | Recurrentes del proceso diario | Recurrente mensual | Correr el proceso diario dos veces, también al mismo tiempo | No duplica y alcanza los días que no corrió | ✅ CI-B | `recurring-transactions`, `failure` |
| CP-26 | Proyección del calendario | Recurrentes y tarjetas | Simulador a una fecha futura | Suma exactamente los eventos del calendario | ✅ CI-B | `calendar` |
| CP-27 | Búsqueda sin acentos | Movimientos con acentos | Buscar "cafe" | Encuentra "Café"; `%` y `_` se toman como texto | ✅ CI-B | `movements` |
| CP-28 | "Hoy" según la zona del usuario | Usuarios en UTC+14 y UTC−11 | Registrar y consultar | La fecha es la del usuario | ✅ CI-B | `failure` |
| CP-29 | Dashboard de usuario nuevo | Usuario sin movimientos | `GET /dashboard` | Ceros y un solo mes de historia | ✅ CI-B | `dashboard` |

## Asistente Piggy (RF7)

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Archivo |
|---|---|---|---|---|---|---|
| CP-30 | Cuota de consultas | Usuario premium con 2 consultas libres | 5 turnos al mismo tiempo | Pasan 2, el resto recibe 429 | ✅ CI-B | `conversations` |
| CP-31 | Plan normal | Usuario normal | Abrir un turno de chat | Rechazado aunque el wrapper lo pida | ✅ CI-B | `conversations` |
| CP-32 | Registrar gasto sin confirmar | Usuario con cuenta de efectivo | "compré tacos por 250" (herramienta `create_transaction` sin confirmar) | Muestra el resumen; no guarda nada | ✅ W | [`create-transaction.tool.spec.ts`](https://github.com/RaulHMV/mincome-ai-wrapper/blob/main/src/mcp/tools/create-transaction.tool.spec.ts) |
| CP-33 | Registrar gasto confirmado | Resumen aceptado | El usuario responde "sí" | Un `POST /transactions` como el usuario, con `Idempotency-Key` | ✅ W | `create-transaction.tool.spec.ts` |
| CP-34 | Saldo insuficiente por chat | El backend responde 409 | Confirmar el gasto | Piggy explica el motivo del backend; no se guarda | ✅ W | `create-transaction.tool.spec.ts` |
| CP-35 | Categoría ambigua | Categorías "Salud" y "Salud mental" | Pedir la categoría "sal" | Pregunta cuál, con las opciones | ✅ W | [`transaction-draft.spec.ts`](https://github.com/RaulHMV/mincome-ai-wrapper/blob/main/src/finance/transaction-draft.spec.ts) |

## Despliegue (pruebas de humo)

| ID | Caso | Precondiciones | Pasos | Resultado esperado | Obtenido | Dónde |
|---|---|---|---|---|---|---|
| CP-36 | Backend desplegado | Versión nueva publicada y migrada | `GET /api/v1/health` por la URL pública | 200; si falla, `live` regresa a la versión anterior | ✅ D | Workflow Deploy del backend |
| CP-37 | IA desplegada | Versión nueva publicada | Invocar la versión con `GET /v1/health` | `statusCode` 200 antes de mover `live` | ✅ D | Workflow Deploy del wrapper |
| CP-38 | Web desplegada | Archivos en S3 | `GET` a la URL de CloudFront y a una ruta interna (`/tarjetas`) | 200 | ✅ D | Workflow Deploy del front |
| CP-39 | APK publicado | APK firmado | Descargar `/downloads/mincome.apk` | 200 `application/vnd.android.package-archive`, firma v2/v3 verificada | ✅ D | Job `android` del Deploy del front |
