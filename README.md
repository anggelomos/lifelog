# lifelog

Sistema self-hosted que ingiere las fotos del celular Android, las clasifica y las enruta a flujos. La primera pieza es `lifelog-router/`.

Estado: solo scaffolding. Todavía no hay código de aplicación; se escribe cuando se apruebe el build plan.

## Layout

- `lifelog-router/`: el router (ingesta vía Syncthing, clasificación con Jev 1.14, despacho a flujos).
  - `flows/`: un archivo por flujo, clases con interfaz fija y registro en config.
  - `notify/`: módulo de notificaciones (solo log en v1).
- Notas y documentación: en la carpeta hermana `../lifelog-notes/`, fuera de este repo.

Reglas para agentes: ver [AGENTS.md](AGENTS.md).
