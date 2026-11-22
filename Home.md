# Mr.Boleta (Proyecto Final)

## Contexto
Mr.Boleta es una tiquetera virtual para venta de boletas de eventos (enfocada en conciertos y eventos musicales), donde el comprador explora un catalogo, elige la localidad y cantidad, inicia sesión con Google y completa el pago mediante **Mercado Pago (Checkout Pro)** en pesos colombianos. En el detalle del evento, un
mapa del recinto muestra las localidades por colores con sus precios, cupos y asientos referenciales. Al crear un evento, el administrador elige el plano: el recinto genérico generado a partir de las localidades o el plano preestablecido del Movistar Arena (Tribuna Fan, Platea 101-106, Piso 2 y Piso 3), con vista previa y localidades sugeridas editables. El sistema reserva los cupos de esa localidad durante 10 minutos mientras se confirma el pago, y una vez aprobado genera un código QR único por cada boleta y lo envía por correo. Además del rol Comprador existe un rol Administrador que crea, publica, edita y desactiva los eventos y sus localidades (Con precio y Aforo en pesos colombianos). el backend se construye en Node.js con base de datos SQL.

## Grupo de Trabajo
| Código     | Nombre             | Rol                  | Tareas                                                                        |
| ---------- | ------------------ | -------------------- | ----------------------------------------------------------------------------- |
| 2220241003 | Santiago Primo     | Back-end developer   | Manejo de API, modelo de datos, inventario, ordenes y panel de administrador. |
| 2220241090 | Juan Berbesí       | Frond-end developer  | Catalogo, búsqueda, detalles, carrito y mis boletas.                          |
| 2220241016 | Sergio Gutiérrez   | Database developer   | Neon, Mercado Pago, QR, correo, despliegue y pruebas de integración.        |
