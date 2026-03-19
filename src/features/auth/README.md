# `src/features/auth/`

Feature de **autenticación/autorización**: sesiones, usuarios autenticados, permisos/roles y helpers asociados.

## Qué suele vivir acá

- UI específica (login form, logout button, etc.) en `components/`.
- Estado/ciclo de auth (session, current user) en `hooks/`.
- Integración con proveedor (NextAuth, Clerk, custom) en `services/`.
- Server Actions de auth en `actions/`.
- Tipos públicos (`AuthUser`, etc.) en `types.ts`.

