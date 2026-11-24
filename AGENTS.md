# Lifelog: guía para agentes

Lifelog es un sistema self-hosted que ingiere las fotos del celular Android, las clasifica y las enruta a flujos. Este repo (`anggelomos/lifelog`, privado) tiene el código. La primera pieza es `lifelog-router/`.

## Links

- Idea (Notion): https://app.notion.com/p/42241ab98366813f8bc2f9e8e1be09d8
- Decisiones (Notion): https://app.notion.com/p/42241ab983668114a148f87da7e13322
- Design doc (Notion): https://app.notion.com/p/42241ab98366813ab9e3f72abe4d3322
- Docs locales: `../lifelog-notes/documentation/IDEA.md` y `../lifelog-notes/documentation/decisions-v1.md`
- Política de git: `../lifelog-notes/documentation/git-policy.md`

## Layout

```
~/Projects/1.ongoing/
  lifelog/                  este repo: solo código
    lifelog-router/         el router (ingesta, clasificación, despacho)
      flows/                un archivo por flujo (clase con interfaz fija)
      notify/               módulo notify (solo log en v1)
      .env.example          placeholders; el .env real lo completa el usuario
    AGENTS.md, CLAUDE.md, README.md, .gitignore
  lifelog-notes/            carpeta hermana, FUERA del repo
    documentation/          IDEA.md, decisions-v1.md, git-policy.md, design doc, build plan
    tasks/                  artefactos de tareas
```

## Reglas

- El código va en este repo. Notas, documentación y artefactos de tareas van en `../lifelog-notes/`, nunca acá.
- No se escribe código de aplicación hasta que el usuario apruebe el build plan. Hoy el repo es solo scaffolding.
- Solo Android en v1. El flujo de comida es un proyecto aparte, más adelante; no entra en `flows/` en v1.

## Datos (Postgres)

- Todo vive en el schema `lifelog` del Supabase self-hosted compartido en lomos-local, con conexión directa a Postgres (no la API REST).
- La app usa su propio rol de Postgres (`lifelog_router`) con permisos solo sobre el schema `lifelog`. Nunca crear tablas en `public`.
- ORM y migraciones: SQLAlchemy 2 + Alembic, acotados a este schema:
  - `version_table_schema = "lifelog"`, así la tabla `alembic_version` vive en `lifelog`.
  - Un filtro `include_name` (con `include_schemas=True`) que solo deja pasar el schema `lifelog`, para que el autogenerate nunca toque ni proponga cambios en otros schemas.
- Un solo dueño de migraciones: solo este proyecto migra `lifelog`. Otras apps pueden leerlo o reflejarlo, pero nunca migrarlo.
- Las migraciones viven en este repo y se commitean.
- Aplicar migraciones en la instancia compartida requiere el OK explícito del usuario, siempre.

## Secretos

- Los secretos viven solo en archivos `.env` que completa el usuario. Ruta elegida: `lifelog-router/.env` (un solo archivo para el router). Plantilla con placeholders: `lifelog-router/.env.example`.
- Referenciar solo la ruta, nunca imprimir, loguear ni commitear valores secretos (API key de TypeSafe, contraseña del rol, etc.).
- No inventar secretos. Si falta uno, pedírselo al usuario.

## Git

- Push libre a `main` en `anggelomos/lifelog` (aprobado por el usuario el 24 nov 2026, America/Montevideo).
- Necesita el OK del usuario antes de: merges de PRs, borrar ramas, aplicar migraciones en el Supabase compartido.
- Force-push: nunca.
- Detalle en `../lifelog-notes/documentation/git-policy.md`.
