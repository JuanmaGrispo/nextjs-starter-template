# `src/features/`

**Core del proyecto.** Cada feature encapsula dominio, UI específica, lógica, tipos y operaciones de servidor.

## Estructura sugerida por feature

- `components/`: componentes específicos de la feature (no “globales”).
- `hooks/`: hooks específicos de la feature.
- `services/`: acceso a datos (fetch, SDKs, repos, etc.) específico de la feature.
- `actions/`: Server Actions (si aplica).
- `types.ts`: tipos públicos de la feature.
- `index.ts`: barrel exports de la feature.

## Reglas

- Nada de “cross-imports” caóticos: si otra feature necesita algo, exportarlo desde `index.ts`.
- Mantener los límites: `features/` es la fuente de verdad del dominio.

