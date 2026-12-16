# Reenvío Gmail → `pagos@mayaksoluciones.com` (alertas Bancolombia)

Documenta el puente que **sí funcionó** (piloto POS Infinito, ago 2026): la alerta llega a Gmail personal y un **filtro** reenvía solo esas alertas a Email Routing de Cloudflare → Worker → `puente-tienda` → panel de confirmación.

## Flujo

```text
Bancolombia
  → soportecarlosromero@gmail.com
  → filtro Gmail (asunto + cuerpo)
  → pagos@mayaksoluciones.com
  → Cloudflare Email Routing → Worker email-inbound-pos
  → POST https://cotiza.mayaksoluciones.com/api/email-inbound          (dev :8095)
  → POST https://pos-sandbox.mayaksoluciones.com/api/email-inbound   (sandbox :8195)
  → puente-tienda :8095 → match monto / sesión
  → panel POS (Esperando → Confirmado)
```

Requisitos mientras corre el piloto: túnel `pos-local` + Caddy `:8080` + MS `:8095`.

## Correo real de Bancolombia (referencia)

| Campo | Valor |
|--------|--------|
| From (nombre) | Alertas y Notificaciones |
| From (email) | `alertasynotificaciones@an.notificacionesbancolombia.com` |
| To | `soportecarlosromero@gmail.com` |
| Subject | `Alertas y Notificaciones` |
| mailed-by | `trans.an.notificacionesbancolombia.com` |
| signed-by | `an.notificacionesbancolombia.com` |

Cuerpo (ejemplo):

```text
Bancolombia: CARLOS, recibiste una transferencia de CARLOS ROMERO por $2,000.00 en tu cuenta *3861 conectada a la llave 86070384 el 08/08/26 a las 16:17. Con llaves es de una y gratis. Dudas al 018000912345.
```

## Filtro Gmail que funciona

**Settings → See all settings → Filters and Blocked Addresses → Create a new filter**

Criterios (Has the words / Includes):

| Campo | Valor |
|--------|--------|
| Subject | `Alertas y Notificaciones` |
| Has the words | `recibiste una transferencia de` |

Gmail **no hace OR** en un solo filtro. Un retiro (`Retiraste $… en …`) **no se reenvía** con el filtro de transferencias: hay que crear **otro** filtro (mismo asunto, Forward to `pagos@…`) con Has the words: `Retiraste`. Igual para `Compraste`, `Hiciste un pago`, `Realizaste una compra`, `Transferiste`.

**No** poner `To: pagos@mayaksoluciones.com` en los criterios. El mail llega **a** `soportecarlosromero@gmail.com`.

Acciones (Create filter):

- **Forward it to:** `pagos@mayaksoluciones.com`
- **Apply the label:** `enviado-pos-infinito` (opcional, solo para ver en Gmail que el filtro corrió)

El resumen del filtro debe verse **así**:

```text
Matches: subject:(Alertas y Notificaciones) ("recibiste una transferencia de")
Do this: Apply label "enviado-pos-infinito", Forward to pagos@mayaksoluciones.com
```

**Incorrecto** (nunca coincide):

```text
Matches: from:(...bancolombia.com) to:(pagos@mayaksoluciones.com)
```

### Subject en la UI de Gmail

Al crear el filtro, a veces Gmail muestra `subject:subject: Alertas y Notificaciones`. Basta con que el asunto coincida con **Alertas y Notificaciones**. No hace falta duplicar la palabra `subject` a mano.

## Dirección de reenvío (obligatoria para el filtro)

El filtro solo puede “Forward it to” si `pagos@…` está **agregada** en Gmail.

1. **Settings → Forwarding and POP/IMAP**
2. **Add a forwarding address:** `pagos@mayaksoluciones.com`
3. Gmail envía un mail de confirmación **hacia** `pagos@` (no hay bandeja: llega al Worker → tabla `notificacion_email_pago`).
4. Abrir el link `https://mail.google.com/mail/vf-...` **con la sesión de** `soportecarlosromero@gmail.com`.
5. En Reenvío, Gmail casi **nunca** muestra la palabra “verified”. Lo correcto es ver `pagos@mayaksoluciones.com` en el desplegable **“Forward a copy of incoming mail to”**.
6. Dejar **Disable forwarding** (no reenviar *todo* el correo). La dirección debe **seguir en la lista** para que el filtro la use.

Si al desactivar el reenvío global desaparecen la dirección y los filtros, hay que volver a agregar `pagos@` y recrear el filtro.

### Confirmar el link desde la BD

```sql
SELECT id, recibido_en, asunto, cuerpo_texto
FROM notificacion_email_pago
WHERE asunto ILIKE '%Gmail Forwarding Confirmation%'
ORDER BY id DESC
LIMIT 3;
```

Copiar la URL `vf-...` y abrirla en el navegador (misma cuenta Gmail).

## Cloudflare (ya configurado)

- Email Routing **enabled** en `mayaksoluciones.com` (MX Cloudflare).
- Regla: `pagos@mayaksoluciones.com` → Worker `email-inbound-pos`.
- Worker: `puente-tienda/workers/email-inbound/`
- Secret: `STORE_KEY` = `puente.store-key` del MS.

Activity log de Email Routing: un reenvío exitoso muestra destino Worker (no solo “Gmail Forwarding Confirmation”).

## Qué no hacer

| Intento | Por qué falla |
|---------|----------------|
| Forward global “copy of all incoming mail to pagos@” | Reenvía **todo** (personales, Nequi, etc.) al POS |
| Filtro solo `From:` Bancolombia + `To: pagos@` | El `To` real es el Gmail personal; el filtro no dispara |
| Probar el filtro enviando un mail **tú** con From “Bancolombia” | Gmail no spoofea ese From; no activa el filtro |
| Buscar bandeja de `pagos@` en el admin de Cloudflare | Email Routing **no** crea inbox; solo enruta |
| SMS / MacroDroid (piloto) | Omitido por ahora; el canal estable es email |

El label `enviado-pos-infinito` en Gmail **no** prueba que llegó al POS. La prueba real es una fila nueva en `notificacion_email_pago` con asunto **Alertas y Notificaciones** y el cuerpo de la transferencia.

## Comprobar en el POS

```sql
SELECT id, recibido_en, asunto, monto, nombre_pagador, referencia_cuenta, estado_vista
FROM notificacion_email_pago
ORDER BY id DESC
LIMIT 10;
```

Esperado tras una consignación QR:

- `asunto`: Alertas y Notificaciones
- `monto` / `nombre_pagador` / `referencia_cuenta` parseados (`3861`)
- panel Tickets: Esperando → Confirmado (countdown)

Prueba directa al inbound (sin Gmail):

```bash
curl -s -X POST https://cotiza.mayaksoluciones.com/api/email-inbound \
  -H 'Content-Type: application/json' \
  -H 'X-Store-Key: change-me-pos-email-inbound' \
  -d '{
    "messageId": "manual-001",
    "subject": "Alertas y Notificaciones",
    "text": "Bancolombia: CARLOS, recibiste una transferencia de CARLOS ROMERO por $2,000.00 en tu cuenta *3861 conectada a la llave 86070384 el 08/08/26 a las 16:17. Con llaves es de una y gratis. Dudas al 018000912345."
  }'
```

## Mejor a medio plazo

Configurar la alerta del banco **directo** a `pagos@mayaksoluciones.com` y retirar el hop de Gmail.
