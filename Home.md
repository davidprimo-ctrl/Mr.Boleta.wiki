# Mr.Boleta (Proyecto Final)

Tiquetera virtual para eventos musicales y conciertos. Versión actual: **v0.3.7** (Entrega Final).

---

## 🌐 Enlaces del Proyecto

- **Aplicación Web (Producción):** https://mr-boleta.vercel.app
- **API Backend:** https://mr-boleta-api.onrender.com/api/eventos
- **Documentación Swagger / OpenAPI 3:** https://mr-boleta-api.onrender.com/api/docs
- **Repositorio de GitHub:** https://github.com/davidprimo-ctrl/Mr.Boleta

---

## 📋 Contexto del Software

**Mr.Boleta** es una tiquetera virtual desarrollada para la venta de boletas de eventos musicales en Colombia:

1. **Catálogo y Selección Interactiva:** El comprador explora los conciertos disponibles y, en el detalle de cada evento, visualiza un plano interactivo SVG con selector de zonas y precios. El sistema cuenta con tres tipos de planos:
   - **Recinto genérico:** Generado automáticamente a partir de las localidades creadas.
   - **Movistar Arena:** Con Tribuna Fan, Platea 101-106, Piso 2 y Piso 3.
   - **Vive Claro:** Con LPU PIT 1 y 2, Platea 1 y 2, y sillas numeradas 101 a 132.
2. **Reserva y Concurrencia:** Al iniciar la compra, el sistema descuenta los cupos de forma atómica y los reserva durante **10 minutos**, liberándolos automáticamente si la orden expira.
3. **Pagos Seguros:** Integración completa con **Mercado Pago Checkout Pro** en pesos colombianos (COP) mediante webhooks idempotentes y verificación criptográfica.
4. **Boletas Digitales con QR y Correo:** Al confirmarse el pago, se genera un código QR único por boleta (UUID) y se envía automáticamente por correo al comprador vía Nodemailer.
5. **Panel de Administrador (`/admin`):**
   - Gestión integral de eventos y localidades (creación, edición de plano/zonas, publicación y desactivación).
   - **Reporte de ventas (HU09):** Métricas de ventas aprobadas, ingresos en COP, boletas vendidas y aforo restante.
   - **Control de acceso (Check-in con cámara):** Lector de QR en tiempo real para verificar entradas y prevenir duplicados.
6. **Arquitectura:** Ver el detalle completo en [Diagrama de Arquitectura](Diagrama-de-Arquitectura).

---

## 👥 Grupo de Trabajo

| Código | Nombre | Rol | Tareas |
| :--- | :--- | :--- | :--- |
| 2220241003 | Santiago Primo | Back-end developer | Manejo de API, modelo de datos, inventario, órdenes y panel de administrador. |
| 2220241090 | Juan Berbesí | Front-end developer | Catálogo, búsqueda, detalles, carrito y mis boletas. |
| 2220241016 | Sergio Gutiérrez | Database developer | Neon, Mercado Pago, QR, correo, despliegue y pruebas de integración. |
