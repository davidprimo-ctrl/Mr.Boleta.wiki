## 1. lenguajes
- **TypeScript:** El modelo de dominio (Usuario, Evento, Localidad, Orden, DetalleOrden, Boleta) ya está definido con tipos (id, decimal, datetime, int), y TypeScript nos permite llevarlos directo al código sin reescribirlos, reduciendo errores entre frontend y backend.

- **JavaScrip:** Lenguaje base de Node.js y React. Es el lenguaje que corre tanto en el servidor (Node) como en el navegador (React), lo que simplifica compartir lógica y tipos entre las dos partes del proyecto.

- **SQL:** Lenguaje para consultas y migraciones sobre la base de datos relacional. Necesario para modelar las relaciones (localidades por evento, boletas por orden) y para las migraciones que genera Prisma.

## 2. Frameworks y Librerias
- **React:** Librería de JavaScript para construir interfaces de usuario dinámicas. Encaja con los mockups ya diseñados (catálogo de eventos, selección de localidad y cantidad) y Vite acelera el arranque y la recarga en desarrollo frente a otras herramientas más pesadas.

- **Tailwind CSS:** Framework de CSS basado en clases utilitarias. Permite aplicar rápido la identidad visual de Mr.Boleta (fondo navy, acentos azules) definida en los mockups, sin escribir hojas de estilo desde cero.

- **Prisma (ORM):** Capa de acceso a datos y generador de migraciones para PostgreSQL. Traduce el diagrama de clases a un esquema y genera las migraciones, evitando escribir el CRUD básico a mano.

## 3. Plataforma y Backend
- "Node.js + Express:" Entorno de ejecución de JavaScript en el servidor y framework para exponer la API. Es el stack que el equipo ya definió, express es suficiente para las rutas de esta entrega (eventos, localidades, órdenes, boletas) sin necesitar una estructura más pesada.

- "PostgreSQL:" Base de datos relacional. El modelo tiene relaciones estrictas que deben cumplirse siempre (una orden pertenece a un único evento, una localidad no puede vender más cupos de los que tiene), y eso lo garantiza mejor una base de datos relacional que una NoSQL.

- "Auth0 (Google):" Servicio de autenticación externo. Delega el inicio de sesión con Google y el manejo seguro de credenciales a un proveedor especializado, en vez de construir y mantener esa lógica dentro del proyecto.

- "Mercado Pago (Checkout Pro):" Pasarela de pago. Se eligió porque entrega credenciales de prueba sin exigir RUT (a diferencia de Wompi) y permite cobrar en COP con tarjetas y cuentas de prueba, sin mover dinero real. La integración usa el patrón Adaptador, así que el modo simulado (`PAYMENT_PROVIDER=mock`) queda disponible como respaldo.

## 4. Herramientas de Desarrollo
- "Git + GitHub": Sistema de control de versiones y repositorio en la nube. Permite que los tres integrantes del equipo (David, Juan Pablo y Sergio) trabajen en paralelo y mantengan el historial de cambios.

- "Visual Studio Code:" Editor de código. Tiene extensiones para TypeScript, ESLint, Prisma y PostgreSQL que agilizan el trabajo diario sobre este stack específico.

- "Jest + Supertest:" Librerías de pruebas unitarias y de integración para la API. Permiten verificar automáticamente reglas críticas como la reserva de cupos o la generación de QR, sin depender de probar todo a mano.

- "Swagger / OpenAPI:" Descripción: Herramienta de documentación interactiva de la API. Justificación: Le permite al docente, como cliente del proyecto, ver y probar los endpoints sin necesidad de leer el código fuente.