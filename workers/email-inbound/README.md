# Cloudflare Email Worker — POS pagos

El Worker recibe el correo (Email Routing) y hace POST a `/api/email-inbound` del puente.

| Variable | Destino | Cuándo se usa |
|----------|---------|----------------|
| `INBOUND_URL` | `https://cotiza.mayaksoluciones.com/api/email-inbound` | Correos de prueba (`pagos@…`) → laptop de desarrollo |
| `INBOUND_URL_SANDBOX` | `https://pos-sandbox.mayaksoluciones.com/api/email-inbound` | Los mismos correos de prueba, copia al sandbox |
| `INBOUND_URL_TIENDA` | `https://tienda-infinito.mayaksoluciones.com/api/email-inbound` | Solo si el destinatario contiene `tienda-infinito` |

Si al menos un POST responde OK, el correo se acepta. El resto puede estar apagado.

## Deploy

```bash
cd puente-tienda/workers/email-inbound
export CLOUDFLARE_API_TOKEN=$(cat ~/.config/cloudflare/mayak-dev.token)
npx wrangler deploy
npx wrangler secret put STORE_KEY   # misma clave que puente.store-key (solo la 1ª vez / si cambia)
```

Reglas Email Routing:

- `pagos@mayaksoluciones.com` → este Worker (fan-out a cotiza + pos-sandbox)
- `tienda-infinito@mayaksoluciones.com` → este Worker (solo `INBOUND_URL_TIENDA`)

El banco de la caja standalone debe usar **esa** segunda dirección, no `pagos@`.

## DNS / túnel de la tienda

CNAME `tienda-infinito.mayaksoluciones.com` → túnel **tienda-infinito** (`cf623430-1915-4236-82cf-7256421a9102.cfargotunnel.com`), no `pos-local`. Token en `~/.cloudflared/tienda-infinito.token`. Plantilla YAML: `intinito-launcher/src/main/resources/cloudflared/config-tienda-infinito.yml.example`.

## Requisitos locales (dev / sandbox)

- Dev: túnel + Caddy `:8080` + puente `:8095`
- Sandbox: túnel + Caddy `:8180` + puente `:8195`
