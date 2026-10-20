# Gestión de la Configuración del Software (GCS) – Mr.Boleta

## 1. Objetivo
Controlar de forma ordenada los cambios del proyecto Mr.Boleta, de modo que cada versión sea identificable, reproducible y trazable: quién hizo cada cambio, cuándo, por qué y quién lo aprobó.

## 2. Herramientas
| Herramienta | Uso en la GCS |
|---|---|
| **Git** | Control de versiones local |
| **GitHub** | Repositorio remoto, Pull Requests, revisiones de código y wiki |
| **GitHub Projects** | Planeación por sprints y trazabilidad tarea → PR ([tablero](https://github.com/users/juanberbesi-tech/projects/1/views/1)) |
| **npm** (`package-lock.json`) | Control de versiones de las dependencias |
| **Prisma Migrate** | Control de versiones del esquema de la base de datos |

## 3. Elementos de configuración (EC)
Son los artefactos que se versionan y controlan:

| ID | Elemento | Ubicación | Responsable |
|---|---|---|---|
| EC-01 | Código del backend (API) | `backend/src/` | Santiago |
| EC-02 | Código del frontend | `frontend/src/` | Juan Pablo |
| EC-03 | Esquema de la base de datos | `backend/prisma/schema.prisma` | Santiago |
| EC-04 | Migraciones de la base de datos | `backend/prisma/migrations/` | Santiago |
| EC-05 | Datos de ejemplo (seed) | `backend/prisma/seed.ts` | Santiago |
| EC-06 | Dependencias y versiones | `package.json` y `package-lock.json` | Todos |
| EC-07 | Plantillas de configuración | `backend/.env.example`, `frontend/.env.example` | Sergio |
| EC-08 | Configuración de herramientas | `tsconfig.json`, `vite.config.ts`, `prisma7.config.ts`, `eslint.config.js` | Todos |
| EC-09 | Documentación | Wiki de GitHub | Todos |

**No son elementos de configuración** (se excluyen con `.gitignore`):
- `.env`: contiene credenciales (base de datos, Auth0). Se comparte por canal privado.
- `node_modules/`: se regenera con `npm install`.
- `backend/src/generated/`: código que Prisma genera automáticamente (`prisma generate`).
- `dist/`: resultado de la compilación.

## 4. Estructura del repositorio (monorepo)
Mr.Boleta/
├── backend/ → API: Node.js + Express + TypeScript + Prisma
├── frontend/ → Interfaz: React + Vite + TypeScript + Tailwind
├── .gitignore
└── README.md


## 5. Estrategia de ramas (Git Flow simplificado)

| Rama | Propósito | Reglas |
|---|---|---|
| `main` | Versión estable, la que se entrega | Solo recibe cambios desde `develop` en cada entrega |
| `develop` | Integración del trabajo del equipo | Rama por defecto; solo recibe cambios por Pull Request |
| `feature/<nombre>` | Una funcionalidad o tarea | Sale de `develop` y vuelve a `develop` por Pull Request |

**Ramas creadas en este avance:** `feature/frontend-setup`, `feature/config-servicios`, `feature/modelo-datos`, `feature/api-eventos`, `feature/catalogo`, `feature/auth0-login`, `feature/ordenes`, `feature/mapa-comprar`, `feature/pago-simulado`.


main ●─────────────────────────────────────────────● v0.2.0
\ /
develop ●────●────●────●────●────●────●────●────●
\ / \ / \ / \ / \ /
feature/* ● ● ● ● ●


## 6. Convención de commits
Se usa el formato **Conventional Commits**: `tipo(alcance): descripción`

| Tipo | Cuándo | Ejemplo real del proyecto |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat(ordenes): creación de órdenes con reserva de cupos por 10 minutos y expiración automática` |
| `fix` | Corrección de un error | `fix(frontend): fecha con mayúscula solo en la primera letra` |
| `chore` | Configuración o mantenimiento | `chore: estructura inicial del backend con Express y TypeScript` |
| `docs` | Documentación | `docs: guía de instalación en el README` |
| `test` | Pruebas | `test(ordenes): pruebas de reserva de cupos` |

## 7. Proceso de control de cambios
Todo cambio sigue este flujo:

1. **Solicitud:** el cambio se registra como **issue** en GitHub Projects, con responsable, sprint y estimación.
2. **Desarrollo:** el responsable crea una rama `feature/...` desde `develop` actualizado (`git pull`).
3. **Commits:** cambios pequeños con la convención de la sección 6.
4. **Pull Request:** hacia `develop`, con descripción de lo hecho y `Closes #<issue>`.
5. **Revisión:** **otro integrante** revisa el código (*Files changed*) y lo aprueba. **Nadie aprueba su propio PR.** Los revisores rotan entre los tres integrantes.
6. **Integración:** *merge* a `develop`. El issue se cierra y pasa a **Hecho**.
7. **Liberación:** en cada entrega, `develop` se fusiona en `main` y se crea una **etiqueta de versión**.

**Checklist del revisor:**
- [ ] La base del PR es `develop`
- [ ] No se incluye ningún archivo `.env` ni `node_modules`
- [ ] El código funciona localmente
- [ ] Los nombres y el mensaje de commit siguen las convenciones

## 8. Líneas base y versionado
Se usa **Versionado Semántico** (`MAYOR.MENOR.PARCHE`) con etiquetas de Git:

| Versión | Entrega | Contenido |
|---|---|---|
| `v0.1.0` | Corte 1 | Documentación inicial, requisitos y diseño |
| `v0.2.0` | Avance 2 | Catálogo, detalle con mapa de localidades, login con Google, órdenes con reserva de 10 minutos, pago simulado y boletas con QR |
| `v1.0.0` | Entrega final | Versión completa |

## 9. Gestión de entornos y variables
- La configuración sensible **nunca** se escribe en el código: se usan **variables de entorno**.
- `backend/src/config/env.ts` **valida al arrancar** que existan las variables obligatorias.
- `.env.example` documenta **qué variables** se necesitan, **sin valores reales**.
- El proveedor de pagos se cambia **sin tocar código**: `PAYMENT_PROVIDER=mock` o `wompi`.

| Variable | Parte | Descripción |
|---|---|---|
| `DATABASE_URL` | Backend | Conexión a PostgreSQL (Neon) |
| `AUTH0_DOMAIN`, `AUTH0_AUDIENCE` | Backend | Validación de tokens de Auth0 |
| `PAYMENT_PROVIDER` | Backend | Pasarela de pagos: `mock` o `wompi` |
| `FRONTEND_URL`, `API_URL` | Backend | Direcciones del frontend y del backend |
| `VITE_API_URL` | Frontend | Dirección de la API |
| `VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID`, `VITE_AUTH0_AUDIENCE` | Frontend | Login con Auth0 |

## 10. Control de dependencias y de la base de datos
- **Dependencias:** se versiona `package-lock.json` para que todos instalen **exactamente las mismas versiones**. Las críticas se fijan explícitamente (ej. `prisma@7.10.1`, ver riesgo R02).
- **Base de datos:** el esquema solo cambia mediante **migraciones** de Prisma (`npx prisma migrate dev --name <nombre>`). Cada migración queda versionada en `backend/prisma/migrations/` con su SQL.

## 11. Auditoría y trazabilidad
Cada funcionalidad se puede rastrear de punta a punta:

**Issue** (GitHub Projects) → **rama** `feature/...` → **commits** → **Pull Request** (con revisión) → **merge** en `develop` → **versión** en `main`

| Tarea | Rama | PR |
|---|---|---|
| Setup del frontend | `feature/frontend-setup` | #1 |
| Variables de entorno, Neon y Auth0 | `feature/config-servicios` | #2 |
| Modelo de datos con Prisma | `feature/modelo-datos` | #3 |
| API de catálogo | `feature/api-eventos` | #5, #6 |
| Catálogo con búsqueda y detalle | `feature/catalogo` | #7 |
| Inicio de sesión con Google | `feature/auth0-login` | #8 |
| Órdenes con reserva de 10 minutos | `feature/ordenes` | #9 |
| Mapa de localidades y botón Comprar | `feature/mapa-comprar` | #__ |
| Pago simulado y boletas con QR | `feature/pago-simulado` | #__ |

## 12. Roles en la GCS
| Rol | Integrante | Responsabilidad |
|---|---|---|
| Administrador del repositorio | Santiago | Ramas, permisos, versiones y etiquetas |
| Revisores | Todos (rotativo) | Aprobar los Pull Requests de los compañeros |
| Responsable de configuración de entornos | Sergio | Variables de entorno, servicios externos y despliegue |