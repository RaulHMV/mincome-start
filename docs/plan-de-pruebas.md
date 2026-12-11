# 🧪 Plan de pruebas · Mincome

[⬅️ Volver al README](../README.md#-entrega-final-evidencia-por-criterio) · Casos: [casos-de-prueba.md](casos-de-prueba.md) · Defectos: [registro-de-defectos.md](registro-de-defectos.md)

## 1. Objetivo

Comprobar que Mincome cumple sus requisitos funcionales (RF1–RF10) y no funcionales (seguridad, integridad del dinero, disponibilidad), que un cambio no rompe lo que ya funcionaba y que cada versión desplegada en AWS responde antes de que la usen los usuarios.

## 2. Alcance

| Se prueba | Cómo |
|---|---|
| API del backend: autenticación, perfil, cuentas, categorías, transacciones, presupuestos y alertas, apartados, tarjetas y pagos, recurrentes, calendario y simulador, movimientos, dashboard, conversaciones de Piggy | Pruebas de integración contra PostgreSQL real |
| Reglas de dinero, fechas y zonas horarias | Pruebas unitarias |
| Seguridad: tokens, permisos, entradas hostiles, datos de tarjeta, carreras | Pruebas de integración y unitarias dedicadas |
| Asistente Piggy: herramientas MCP, cálculos financieros, registro de gastos por chat | Pruebas unitarias y de integración del servidor MCP |
| Paquete de cada Lambda (que arranque sin `node_modules`) | Prueba del paquete |
| Cada despliegue a producción | Pruebas de humo automáticas en los workflows Deploy |
| Interfaz web y app Android | Pruebas manuales siguiendo el [manual de usuario](manual-de-usuario.md) |

**Fuera de alcance:** pruebas de carga y estrés, y llamadas reales a OpenAI en las pruebas automáticas, que tienen costo por uso. El modelo se sustituye por uno falso.

## 3. Niveles y tipos de prueba

| Nivel | Qué cubre | Herramienta | Dónde | Cuántas |
|---|---|---|---|---:|
| Unitarias (backend) | Dinero, fechas, permisos, configuración, clientes de AWS, claims de Cognito | Jest | `mincome-backend/src/**/*.spec.ts` | 118 |
| Integración (backend + PostgreSQL) | Cada endpoint por HTTP con la base real, flujos completos y escenarios de falla | Jest + Supertest + PostgreSQL 16 | `mincome-backend/test/*.e2e-spec.ts` | 163 |
| Paquete Lambda (backend) | El paquete de esbuild arranca y atiende eventos de API Gateway, Cognito y Scheduler | Node | `mincome-backend/scripts/test-lambda-bundle.mjs` | 8 |
| Unitarias e integración (wrapper de IA) | Herramientas MCP por un cliente MCP real en memoria, proyección de saldo, recomendación de tarjeta, flujo del chat, registro de gastos | Jest | `mincome-ai-wrapper/src/**/*.spec.ts` | 61 |
| Humo en producción | `/health` del backend, invocación real de la Lambda de IA, URL pública de la web y descarga del APK | GitHub Actions + `curl` / AWS CLI | Workflows **Deploy** de cada repo | 4 |
| Manual (web y Android) | Flujos del usuario en el navegador y en el celular | Navegador y teléfono Android | [Manual de usuario](manual-de-usuario.md) | — |

Las pruebas de seguridad no son un nivel aparte: están dentro de las de integración ([`failure-scenarios.e2e-spec.ts`](https://github.com/RaulHMV/mincome-backend/blob/main/test/failure-scenarios.e2e-spec.ts), [`auth.e2e-spec.ts`](https://github.com/RaulHMV/mincome-backend/blob/main/test/auth.e2e-spec.ts)) y de las unitarias ([`cognito-claims.spec.ts`](https://github.com/RaulHMV/mincome-backend/blob/main/src/auth/cognito-claims.spec.ts), [`internal-api.guard.spec.ts`](https://github.com/RaulHMV/mincome-backend/blob/main/src/auth/internal-api.guard.spec.ts)).

## 4. Ambientes

| Ambiente | Para qué | Base de datos |
|---|---|---|
| Local | Desarrollo: `npm test` y `npm run test:e2e` | PostgreSQL local (`TEST_DB_*`) |
| CI (GitHub Actions) | Cada pull request: lint, tipos y todas las pruebas | PostgreSQL 16 como servicio del job |
| Producción (AWS) | Pruebas de humo después de cada despliegue | RDS PostgreSQL (solo se lee `/health`) |

## 5. Datos de prueba

- Cada archivo de integración **borra el esquema y lo vuelve a crear con las migraciones**: las pruebas no dependen del orden ni de datos previos.
- Los usuarios son ficticios. Los tokens se firman con una llave de prueba ([`test/support/tokens.ts`](https://github.com/RaulHMV/mincome-backend/blob/main/test/support/tokens.ts)), con la misma forma que los de Cognito.
- Nunca se usan datos reales de usuarios ni datos de tarjetas (RNF3).

## 6. Criterios de entrada y salida

| | Criterio |
|---|---|
| **Entrada** | El cambio compila y tiene sus pruebas en el mismo PR |
| **Salida de un PR** | Lint, tipos y todas las pruebas en verde. Un PR con checks en rojo no se fusiona |
| **Salida de un despliegue** | La prueba de humo pasa. Si falla en el backend, el alias `live` regresa solo a la versión anterior. Si fallan las migraciones, la versión nueva nunca recibe tráfico |
| **Entrega** | Todas las pruebas en verde en `main` y los casos de [casos-de-prueba.md](casos-de-prueba.md) en ✅ |

## 7. Cómo correrlas

```bash
# Backend (mincome-backend)
npm test                      # unitarias
TEST_DB_PASSWORD=postgres npm run test:e2e   # integración; borra el esquema de mincome_test
npm run test:lambda-bundle    # paquete Lambda

# Wrapper de IA (mincome-ai-wrapper)
npm test
npm run test:lambda-bundle
```

## 8. Responsables

| Rol | Responsabilidad en las pruebas |
|---|---|
| QA Tester / Analista de Calidad | Diseñar y ejecutar los casos, en especial calendario y simulador, y registrar defectos |
| Arquitecto de software | Pruebas del backend, CI y pruebas de humo de los despliegues |
| Administrador de Base de Datos | Migraciones y pruebas de integridad de datos |
| Frontend y UI/UX | Pruebas manuales de la interfaz en web y Android |

## 9. Riesgos y cómo se mitigan

| Riesgo | Mitigación |
|---|---|
| Dos operaciones de dinero al mismo tiempo dejan un saldo incorrecto | Escenarios de carrera: dos gastos simultáneos, diez retiros, doble pago y doble tap con la misma `Idempotency-Key` |
| Fechas mal calculadas según la zona horaria | Pruebas en UTC+14 y UTC−11 |
| La IA depende de un servicio externo | Se prueba con un modelo falso; si OpenAI falla, el chat responde 502 y no cobra la consulta |
| La interfaz no tiene pruebas automáticas | Pruebas manuales con el manual de usuario antes de cada entrega |
| Un despliegue con errores llega a los usuarios | Pruebas de humo y regreso automático a la versión anterior |
