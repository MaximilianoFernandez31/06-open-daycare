<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Proyecto

`open-daycare` es una app de Next.js 16.4.6 con App Router (React 19.3, Tailwind CSS 4 vía Turbopack). `app/` sigue siendo la pantalla inicial de `create-next-app`; la UI del daycare aún no está implementada. La fuente de verdad del diseño son `references/pantallas/*.dc.html` (pantallas en español) y `references/screenshots/*.png`: son maquetas estáticas, no forman parte del build.

## Comandos

- `npm run dev` — servidor de desarrollo en http://localhost:3000 (también reescribe los bloques gestionados de este archivo).
- `npm run build` / `npm start` — build de producción / servir.
- `npm run lint` — ejecuta `eslint` sobre el repo (config flat en `eslint.config.mjs`). No existe `next lint`.
- `npx tsc --noEmit` — typecheck (no hay script de npm).
- `npx playwright test` — e2e (no hay script de npm). Un archivo/test concreto: `npx playwright test tests/example.spec.ts -g "has title"`.
- No hay runner de tests unitarios; Playwright es la única herramienta de test.

## A tener en cuenta

- `playwright.config.ts` no tiene `webServer` y `baseURL` está comentado; el `tests/example.spec.ts` por defecto apunta a playwright.dev. Para testear esta app, ejecuta `npm run dev` y añade `baseURL`/`webServer` o usa URLs absolutas.
- `@/*` apunta a la raíz del repo (`tsconfig.json`), así que los imports son `@/app/...`, no `@/src/...`.
- Tailwind 4 se conecta mediante `turbopack.rules` en `next.config.ts` con `@tailwindcss/turbopack`; los estilos empiezan con `@import "tailwindcss"`. No añadas `tailwind.config.*` ni config de PostCSS.
- `next.config.ts` habilita `cacheComponents`, `partialPrefetching` y `experimental.agentFeedback`. Esta última opción hace que `next dev` también gestione un bloque `nextjs-agent-feedback` en este archivo.
- Solo el contenido entre los marcadores `<!-- BEGIN/END:nextjs-agent-rules -->` lo gestiona `next dev`; mantén las ediciones fuera de esos marcadores.
- `.gitignore` ignora `.playwright.mpc/*` (typo), no `.playwright-mcp/`; no commitees capturas/logs generados desde ahí.

## Flujo de specs

- Los skills de spec-driven viven en `.agents/skills/spec` y `.agents/skills/spec-impl` (`/spec`, `/spec-impl`).
- Los specs van en `specs/` (aún no existe), con config en `specs/.spec-config.yml`. `/spec-impl` solo continúa con un spec cuyo estado signifique "Approved" (Aprobado).

## MCPs

- Las capturas de Playwright y su salida relacionada van en `.playwright-mcp/`.
- Usa el MCP de Context7 para documentación actualizada del framework.

## Spec Driven Development - Skills 
- /spec utilizaremos esta habilidad para crear la especificaciones.
- /spec-impl usaremos esta skill para hacer la especificaciones.

## Reglas de codigo
- Usar codigo limpio, nombres, funciones, variables, etc en inglés.