# Pagos con Mercado Pago (Checkout Pro)

## 1. Por qué Mercado Pago

La pasarela inicial del proyecto era **Wompi**, pero exigía RUT y documentos de comercio para entregar
llaves de prueba (riesgo R01). Se migró a **Mercado Pago Checkout Pro** porque:

- Entrega **credenciales de prueba** sin trámites y permite cobrar en **COP**.
- El checkout (tarjetas, cuentas, cuotas) lo hospeda Mercado Pago: no se manejan datos de tarjeta en Mr.Boleta.
- Encaja con el patrón **Adaptador** ya usado para pagos, sin tocar órdenes ni boletas.

El modo simulado (`PAYMENT_PROVIDER=mock`) sigue disponible como respaldo para la demo.

## 2. Arquitectura

```
Comprador                    Mr.Boleta (frontend)              Backend (API)                Mercado Pago
    │                              │                              │                            │
    │ 1. Pulsa "Pagar"             │                              │                            │
    │─────────────────────────────>│ 2. POST /api/pagos/ordenes/:id                            │
    │                              │─────────────────────────────>│ 3. Crea preferencia (COP)  │
    │                              │                              │───────────────────────────>│
    │                              │ 4. Devuelve init_point       │                            │
    │                              │<─────────────────────────────│                            │
    │ 5. Redirige al checkout      │                              │                            │
    │──────────────────────────────────────────────────────────────────────────────────────────>│
    │ 6. Paga (cuenta y tarjeta de prueba)                                                     │
    │                              │                              │ 7. Webhook "payment"       │
    │                              │                              │<───────────────────────────│
    │                              │                              │ 8. Consulta el pago real   │
    │                              │                              │───────────────────────────>│
    │ 9. Vuelve a /ordenes/:id?payment_id=...                      │                            │
    │─────────────────────────────>│ 10. POST /pagos/mercadopago/confirmar                     │
    │                              │─────────────────────────────>│ 11. Aprueba la orden       │
    │                              │                              │     y genera boletas QR    │
```

Los pasos **7–8** y **9–11** son alternativos y complementarios: si Render estaba dormido y no recibió el
webhook, la confirmación del navegador resuelve el pago; si el comprador cierra la pestaña, el webhook lo
resuelve. Ambos caminos son **idempotentes**.

## 3. Endpoints

| Método | Ruta | Sesión | Para qué |
|---|---|---|---|
| `POST` | `/api/pagos/ordenes/:id` | Sí | Crea la preferencia y devuelve `urlPago` (`init_point`) |
| `POST` | `/api/pagos/mercadopago/webhook` | No | Aviso de Mercado Pago; consulta el pago real |
| `GET` | `/api/pagos/mercadopago/webhook` | No | Igual, para la verificación de URL del panel |
| `POST` | `/api/pagos/mercadopago/confirmar` | Sí | Confirma al volver del checkout con `{ paymentId }` |
| `GET` | `/api/pagos/mercadopago/config` | No | Diagnóstico sin exponer el token (`?verificar=1` valida en vivo) |

Documentación interactiva: `https://mr-boleta-api.onrender.com/api/docs`.

## 4. Cómo se actualiza la orden

1. El backend consulta el pago a Mercado Pago (`GET /v1/payments/:id`).
2. Toma `external_reference` (id de la orden) y el `status` real.
3. Según el estado:

| Estado del pago | Acción | Efecto |
|---|---|---|
| `approved` | `aprobarOrden` | Orden `APROBADA`, se generan las boletas con QR y se envían por correo |
| `rejected`, `cancelled`, `refunded`, `charged_back` | `rechazarOrden` | Orden `RECHAZADA` y se liberan los cupos |
| `pending`, `in_process`, `authorized` | Ninguna | La orden sigue `PENDIENTE`; el frontend refresca cada 5 s |
| Orden ya procesada | Se ignora | Evita duplicar boletas (error 409 controlado) |

4. La orden guarda la referencia del pago (`referenciaPago = MP-<id>`) para auditoría.

## 5. Variables de entorno

```env
PAYMENT_PROVIDER=mercadopago
MP_ACCESS_TOKEN=APP_USR-...   # pestaña "Prueba" para la demo
MP_WEBHOOK_SECRET=            # opcional
API_URL=https://mr-boleta-api.onrender.com
FRONTEND_URL=https://mr-boleta.vercel.app
```

- Mercado Pago usa `APP_USR-` en **prueba y producción**; el entorno lo define la pestaña de credenciales.
- `MP_WEBHOOK_SECRET` es opcional: si se configura, se valida la firma `x-signature` (HMAC SHA-256).
- El token **nunca** se versiona: `.env` está en `.gitignore` y en producción se carga en Render.

## 6. Prueba de punta a punta (entorno de prueba)

1. En **Mercado Pago Developers** → aplicación **MrBoleta** → **Cuentas de prueba**, crear una cuenta
   **Comprador** de Colombia y guardar usuario/contraseña (no es un correo normal).
2. Comprar una boleta en `https://mr-boleta.vercel.app` e ir a la orden → **Pagar**.
3. En el checkout, entrar con la **cuenta de prueba comprador** (ventana de incógnito para no mezclar sesiones).
4. Pagar con una **tarjeta de prueba** de Colombia (CVV `123`) o con el **dinero ficticio** de la cuenta.
5. Mercado Pago devuelve a `/ordenes/:id?payment_id=...`: se ve “Confirmando tu pago…”, la orden pasa a
   **Pagada** y aparecen las boletas con QR.
6. Verificar en `/admin` → **Validar boletas (QR)** que la boleta se marca `USADA` una sola vez.

> Vendedor y comprador deben ser del **mismo entorno**. Si el vendedor usa credenciales de prueba y el
> comprador entra con una cuenta real, Mercado Pago responde “Una de las partes con la que intentas hacer el
> pago es de prueba”.

## 7. Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| “Una de las partes … es de prueba” | Comprador real contra vendedor de prueba | Usar una cuenta de prueba comprador |
| El checkout pide iniciar sesión con la cuenta real | Sesión activa de Mercado Pago | Cerrar sesión o usar incógnito |
| “La reserva ya no está vigente” (409) | Pasaron más de 10 minutos | Crear una orden nueva; al abrir el checkout la reserva se renueva |
| El pago se aprueba pero la orden sigue pendiente | Webhook no llegó (Render dormido) | Abrir la orden: la confirmación del navegador lo resuelve; si no, recargar |
| `502` al iniciar el pago | Token inválido o sin permisos | Revisar `MP_ACCESS_TOKEN` y `GET /api/pagos/mercadopago/config?verificar=1` |
| El correo con QR no llega | Sin `SMTP_*` configurado | Usar Ethereal (vista previa) o configurar SMTP |

## 8. Archivos involucrados

| Archivo | Contenido |
|---|---|
| `backend/src/services/pagos/mercadopago.ts` | Preferencia, consulta del pago, procesamiento idempotente y firma HMAC |
| `backend/src/services/pagos/index.ts` | Selección de pasarela según `PAYMENT_PROVIDER` |
| `backend/src/routes/pagos.routes.ts` | Inicio del pago, webhook, confirmación y diagnóstico |
| `backend/src/config/env.ts` | Validación de la configuración de Mercado Pago |
| `frontend/src/pages/Orden.tsx` | Confirmación al volver y refresco mientras el pago está pendiente |
| `frontend/src/services/api.ts` | Llamadas de pago y confirmación |
| `backend/src/tests/mercadopago.test.ts` | Pruebas de preferencia, estados y firma |
| `backend/src/tests/pagos.test.ts` | Pruebas de rutas, webhook y confirmación |
