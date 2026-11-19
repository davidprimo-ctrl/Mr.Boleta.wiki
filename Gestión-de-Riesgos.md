# Gestión de Riesgos – Mr.Boleta

## 1. Objetivo
Identificar, analizar y controlar los riesgos que pueden afectar el desarrollo, la calidad y la entrega del proyecto Mr.Boleta, y registrar los riesgos que ya se materializaron junto con la respuesta aplicada.

## 2. Metodología

**Probabilidad (P)** e **Impacto (I)** se califican de 1 a 3:

| Valor | Probabilidad | Impacto |
|---|---|---|
| 1 | Baja: poco probable que ocurra | Bajo: retraso de horas, sin afectar la entrega |
| 2 | Media: puede ocurrir | Medio: retraso de días o afecta una funcionalidad |
| 3 | Alta: muy probable o ya ocurrió | Alto: pone en riesgo la entrega o la seguridad |

**Nivel de riesgo = P × I**
- 🟢 **Bajo (1–2):** se acepta y se monitorea.
- 🟡 **Medio (3–4):** requiere un plan de mitigación.
- 🔴 **Alto (6–9):** requiere acción inmediata y plan de contingencia.

**Estrategias de respuesta:** Evitar · Mitigar · Transferir · Aceptar.

## 3. Matriz de riesgos

| P \ I | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| **Alta (3)** | 🟡 R05 | 🔴 R03 | 🔴 R01, R09 |
| **Media (2)** | 🟢 R06 | 🟡 R02, R04, R11, R12 | 🔴 R07, R08 |
| **Baja (1)** | 🟢 | 🟢 | 🟡 R10 |

## 4. Registro de riesgos

| ID | Riesgo | Categoría | P | I | Nivel | Estrategia | Mitigación (prevenir) | Contingencia (si ocurre) | Responsable | Estado |
|---|---|---|---|---|---|---|---|---|---|---|
| R01 | La pasarela de pagos exige RUT y documentos de comercio para entregar llaves sandbox (ocurrió con Wompi) | Externo | 3 | 3 | 🔴 9 | Mitigar | Diseñar los pagos con el patrón Adaptador para no depender de un solo proveedor | Se cambió a Mercado Pago Checkout Pro, que da credenciales de prueba sin RUT; el modo simulado (`PAYMENT_PROVIDER=mock`) queda como respaldo | Sergio | ✅ Controlado |
| R02 | Instalar una versión inestable de una dependencia (Prisma 8 RC) que rompe el proyecto | Técnico | 2 | 2 | 🟡 4 | Mitigar | Fijar versiones estables (`prisma@7.10.1`) y versionar `package-lock.json` | Desinstalar y reinstalar la versión estable; borrar archivos generados | Santiago | ⚠️ Materializado – resuelto |
| R03 | La base de datos Neon (plan gratis) se suspende por inactividad y las conexiones fallan (error P1001) | Técnico | 3 | 2 | 🔴 6 | Mitigar | Agregar `connect_timeout=30` a la `DATABASE_URL` | Reintentar la conexión; despertar la BD desde la consola de Neon | Sergio | ⚠️ Materializado – resuelto |
| R04 | Fusionar un Pull Request en la rama equivocada (`main` en vez de `develop`) | Proceso / GCS | 2 | 2 | 🟡 4 | Evitar | Rama por defecto del repositorio = `develop`; revisar la base antes de aprobar | Crear un PR desde la rama de la funcionalidad hacia `develop` | Santiago | ⚠️ Materializado – resuelto |
| R05 | Entornos de desarrollo incompletos (Node/Git sin instalar, política de PowerShell, `.env` faltante) | Entorno | 3 | 1 | 🟡 3 | Mitigar | Guía de instalación en el wiki; usar Command Prompt; `.env.example` como plantilla | Soporte entre integrantes y compartir el `.env` por canal privado | Todos | ⚠️ Materializado – resuelto |
| R06 | OneDrive o procesos abiertos bloquean archivos al cambiar de rama | Entorno | 2 | 1 | 🟢 2 | Aceptar | Pausar OneDrive y detener los servidores antes de `git checkout` | Reintentar el checkout y luego `git pull` | Todos | ⚠️ Materializado – resuelto |
| R07 | Exposición de credenciales (subir el `.env` con contraseñas a GitHub) | Seguridad | 2 | 3 | 🔴 6 | Evitar | `.env` en `.gitignore`; solo se versiona `.env.example`; revisar `git status` antes de cada commit | Rotar de inmediato las claves expuestas (Neon, Auth0) y limpiar el historial | Todos | ✅ Controlado |
| R08 | Sobreventa de boletas por compras simultáneas en la misma localidad | Negocio / Técnico | 2 | 3 | 🔴 6 | Mitigar | Reserva de cupos en una transacción con descuento condicional; la BD impide cupos negativos | Anular las órdenes excedentes y notificar al comprador | Santiago | 🔄 Abierto |
| R09 | Retraso en el cronograma por carga académica y fechas de entrega cercanas | Gestión | 3 | 3 | 🔴 9 | Mitigar | Trabajo en paralelo por ramas; tareas pequeñas en GitHub Projects; priorizar el flujo principal | Reducir el alcance del avance a lo esencial y documentar lo pendiente | Todos | 🔄 Abierto |
| R10 | Caída o límites de servicios externos gratuitos (Auth0, Neon, hosting) | Externo | 1 | 3 | 🟡 3 | Aceptar | Configuración por variables de entorno para poder cambiar de proveedor | Migrar a otro proveedor (ej. otra BD PostgreSQL) cambiando solo el `.env` | Sergio | 🔄 Abierto |
| R11 | Conflictos de merge por varios integrantes trabajando en los mismos archivos | Proceso / GCS | 2 | 2 | 🟡 4 | Mitigar | Una rama por tarea; `git pull` de `develop` antes de empezar; PR pequeños | Resolver el conflicto en conjunto con el autor de cada cambio | Todos | 🔄 Abierto |
| R12 | Configuración incorrecta de Auth0 (aplicación sin permiso para la API) | Técnico | 2 | 2 | 🟡 4 | Mitigar | Documentar la configuración de Auth0 (callbacks, API, Application Access) | Revisar el error que devuelve Auth0 y corregir el permiso en el panel | Sergio | ⚠️ Materializado – resuelto |

## 5. Seguimiento: riesgos materializados y lecciones aprendidas

| Fecha | Riesgo | Qué pasó | Respuesta aplicada | Lección aprendida |
|---|---|---|---|---|
| 2026-10-17 | R01 | Wompi pidió RUT para dar acceso al sandbox | Pasarela simulada con patrón Adaptador | Validar los requisitos de los servicios externos antes de comprometerse con ellos |
| 2026-10-17 | R05 | Dos integrantes no tenían Node/Git, y PowerShell bloqueaba npm | Instalación guiada y uso de Command Prompt | Tener una guía de configuración del entorno desde el inicio |
| 2026-10-18 | R02 | `npm i prisma` instaló una versión RC que no generaba el esquema | Reinstalar `prisma@7.10.1` | Fijar versiones exactas de las dependencias críticas |
| 2026-10-18 | R03 | La migración falló porque Neon estaba suspendida | `connect_timeout=30` en la URL | Conocer las limitaciones de los planes gratuitos |
| 2026-10-19 | R04 | El PR de la API se fusionó en `main` | Nuevo PR hacia `develop`; rama por defecto = `develop` | Revisar siempre la rama base antes de fusionar |
| 2026-10-19 | R12 | Auth0 rechazó el login: "Client is not authorized" | Autorizar *User-delegated access* en la API | Revisar las políticas de acceso de los proveedores de identidad |
| 2026-11-19 | R01 | Wompi seguía exigiendo RUT; se migró a Mercado Pago Checkout Pro con credenciales de prueba | Adaptador de pagos reemplazado sin tocar órdenes ni boletas; webhook + confirmación al volver, ambos idempotentes | El patrón Adaptador permite cambiar de pasarela sin reescribir la lógica de negocio |

## 6. Revisión
Este registro se revisa al final de cada sprint y cada vez que se materializa un riesgo nuevo.