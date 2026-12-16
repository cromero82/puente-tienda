# Confirmación pagos electrónicos (puntero)

Specs y contexto vivo están en el almacén cruzado:

- OpenSpec: `../prompts-general-pos/openspec/specs/confirmacion-pagos-electronicos/spec.md`
- Narrativo: `../prompts-general-pos/contextos-ia/confirmacion-pagos-electronicos.md`
- Dual Cursor/OpenSpec: `../prompts-general-pos/DUAL-DOCS-CURSOR-OPENSPEC.md`

Este servicio (:8095) implementa ingesta email, pendientes, asignar, monto distinto y reapertura por faltante.
No asumir reinicio automático desde la IA.
