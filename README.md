# puente-tienda

Microservicio de confirmación de pagos electrónicos (email Bancolombia / QR).

- Puerto: **8095**
- BD: misma PostgreSQL `controlneg_rmx_db`

## Arranque

```bash
cd puente-tienda
mvn spring-boot:run
```

Clave inbound (header `X-Store-Key`): propiedad `puente.store-key` en `application.properties`.

## API

| Método | Ruta | Quién |
|--------|------|-------|
| POST | `/api/email-inbound` | Worker CF (header `X-Store-Key`) |
| GET | `/api/notificaciones/pendientes?sesionId=` | FE polling |
| PUT | `/api/notificaciones/confirmadas` | FE post-countdown `{ historialElectronicoIds: [] }` |
| PUT | `/api/recibos-electronicos/{id}/asignar` | FE ambigüedad `{ notificacionId }` |
| GET | `/api/notificaciones-email?estadoVista=&q=` | Admin: listar correos inbound |
| PUT | `/api/notificaciones-email/{id}/archivar` | Admin |
| DELETE | `/api/notificaciones-email/{id}` | Admin |
| GET/PUT | `/api/plantillas-notificacion-pago/qr-bancolombia` | Plantilla `metodo_pago` id=2 |

## Prueba manual (sin Worker)

```bash
curl -s -X POST http://127.0.0.1:8095/api/email-inbound \
  -H 'Content-Type: application/json' \
  -H 'X-Store-Key: change-me-pos-email-inbound' \
  -d '{
    "messageId": "test-001",
    "subject": "Transferencia recibida",
    "text": "Bancolombia: CARLOS, recibiste una transferencia de JUAN PEREZ por 50000 en tu cuenta *3861 conectada a la llave 86070384 el 31/07/26 a las 20:34. Con llaves es de una y gratis. Dudas al 018000912345"
  }'
```

## Cloudflare Email Routing (activo)

- Dominio: `mayaksoluciones.com` — Email Routing **enabled** (MX Cloudflare).
- Dirección inbound: **`pagos@mayaksoluciones.com`** → Worker `email-inbound-pos` → `https://cotiza.mayaksoluciones.com/api/email-inbound`.
- Secret Worker `STORE_KEY` = `puente.store-key` del MS.
- Código Worker: `workers/email-inbound/`.

### Prueba real de correo

Desde cualquier buzón (Gmail, etc.):

```
To: pagos@mayaksoluciones.com
Subject: prueba POS
Body (texto plano o similar a Bancolombia):
Bancolombia: CARLOS, recibiste una transferencia de JUAN PEREZ por 50000 en tu cuenta *3861 conectada a la llave 86070384 el 31/07/26 a las 20:34. Con llaves es de una y gratis. Dudas al 018000912345
```

Requisitos: túnel `pos-local` + Caddy `:8080` + MS `:8095` corriendo.

### Banco / Gmail (piloto)

Hoy las alertas llegan a Gmail personal y un **filtro** reenvía solo transferencias a `pagos@mayaksoluciones.com`.

Ver guía completa: [`docs/gmail-forward-bancolombia.md`](docs/gmail-forward-bancolombia.md).

Filtro que funciona:

- Subject: `Alertas y Notificaciones`
- Has the words: `recibiste una transferencia de`
- Acción: Forward to `pagos@mayaksoluciones.com` (sin `To: pagos@` en los criterios)

Ideal a medio plazo: alerta Bancolombia **directo** a `pagos@mayaksoluciones.com`.

