# Diagrama de Arquitectura del Software

Arquitectura del sistema **Mr.Boleta** desacoplada en tres capas (Frontend, Backend API y Servicios en la Nube / Base de Datos).

---

## 🏛️ Diagrama de Componentes y Despliegue

```mermaid
graph TD
    User["👤 Usuario / Administrador"]
    
    subgraph FrontendApp ["Frontend (Desplegado en Vercel)"]
        SPA["Single Page Application (React 19 + TypeScript + Vite)"]
        TailwindCSS["Estilos: Tailwind CSS v4"]
        InteractiveMaps["Planos SVG Interactivos (Genérico, Movistar Arena, Vive Claro)"]
        QRScanner["Validador QR: html5-qrcode"]
    end
    
    subgraph BackendApp ["Backend API (Desplegado en Render)"]
        ExpressServer["Servidor Node.js / Express 5 con TypeScript"]
        SwaggerUI["Swagger UI / OpenAPI 3.0.3 (/api/docs)"]
        AuthMiddleware["Middleware JWT (express-oauth2-jwt-bearer)"]
        PrismaClient["Prisma ORM (Data Access Layer)"]
    end
    
    subgraph CloudInfrastructure ["Servicios en la Nube"]
        Auth0Provider["🔐 Auth0 (Identity Provider: OAuth 2.0 / OIDC)"]
        MercadoPagoProvider["💳 Pasarela: Mercado Pago (Checkout Pro COP)"]
        NeonPostgres[("🐘 Base de Datos: PostgreSQL Serverless (Neon Cloud)")]
        EmailProvider["📧 Correo: Nodemailer (Ethereal / SMTP)"]
    end

    User -->|Navegador HTTPS| SPA
    SPA -->|1. Inicio de sesión / Google| Auth0Provider
    SPA -->|2. Peticiones REST con Bearer Token| ExpressServer
    ExpressServer -->|3. Valida firma del Token JWT| Auth0Provider
    ExpressServer -->|4. Consultas y Transacciones ACID| PrismaClient
    PrismaClient -->|PostgreSQL Wire Protocol| NeonPostgres
    ExpressServer -->|5. Crear Preferencia de Pago / Webhooks| MercadoPagoProvider
    ExpressServer -->|6. Envío de Boletas con Códigos QR| EmailProvider
    User -->|7. Pago seguro en pasarela| MercadoPagoProvider
```

---

## 📦 Descripción de Componentes

### 1. Frontend (Capa de Presentación)
- **Alojamiento:** Desplegado de forma continua en **Vercel** (`https://mr-boleta.vercel.app`).
- **Tecnologías:** **React 19**, **TypeScript** y empaquetador **Vite**.
- **Estilos:** **Tailwind CSS v4** para una interfaz moderna y adaptativa.
- **Mapas interactivos:** Renderizado de gráficos vectoriales SVG interactivos con selección de zonas por localidad y zoom:
  - *Recinto genérico:* Generado automáticamente a partir de las localidades.
  - *Movistar Arena:* Tribuna Fan, Platea 101-106, Piso 2 y Piso 3.
  - *Vive Claro:* LPU PIT 1 y 2, Platea 1 y 2, y sillas 101-132.
- **Validador QR:** Escaneo de códigos QR mediante cámara web o dispositivo móvil usando la librería `html5-qrcode` para control de acceso (Check-in en vivo).

### 2. Backend (Capa de Lógica de Negocio y API REST)
- **Alojamiento:** Desplegado en **Render** (`https://mr-boleta-api.onrender.com`).
- **Tecnologías:** **Node.js**, framework **Express 5** y **TypeScript**.
- **Documentación Swagger / OpenAPI 3.0.3:** Especificación interactiva accesible en `/api/docs`.
- **Reglas de negocio y concurrencia:**
  - Control de reserva temporal de 10 minutos con descuento condicional atómico para evitar sobreventa.
  - Webhook idempotente para pagos de Mercado Pago con verificación de firmas criptográficas (`x-signature`).
  - Validación atómica condicional de boletas para impedir reuso o duplicación en la entrada.

### 3. Capa de Datos y Servicios Gestionados en la Nube
- **PostgreSQL en Neon Cloud:** Base de datos relacional serverless conectada mediante **Prisma ORM**, garantizando integridad referencial y transacciones ACID.
- **Auth0 (Identity Provider):** Gestión de autenticación segura vía OAuth 2.0 / OpenID Connect (Google Login y credenciales directas), validando roles (`COMPRADOR` y `ADMIN`).
- **Mercado Pago (Checkout Pro):** Pasarela de pagos para transacciones en pesos colombianos (COP).
- **Nodemailer:** Generación de boletas digitales con código QR único (UUID) y envío automatizado al correo del comprador al confirmarse el pago.
