# SPEC 01 — Feed como home `/`

> **Estado:** Approved
> **Depende de:** —
> **Fecha:** 2026-11-25
> **Objetivo:** Portar `references/pantallas/feed.dc.html` a la ruta `/` de la app Next.js con estilos idénticos, más rutas placeholder para las secciones del sidebar y el login.

## Alcance

**Dentro:**

- Ruta `/` con el layout del feed: sidebar fija de 248px, columna central de 760px y 3 tarjetas (logro, actividad con foto, anuncio).
- Rutas placeholder `/ninos`, `/avisos`, `/mi-cuenta` (con sidebar) y `/login` (sin sidebar) mostrando un bloque "Próximamente".
- Sidebar con marca OpenDayCare / Sala Soles, CTA "Nueva publicación", menú con íconos, bloque de usuaria y enlace de cerrar sesión → `/login`.
- Navegación del menú con `next/link` y estado activo por `usePathname`; "Feed" solo se marca en `/`.
- Datos estáticos tipados en `app/(daycare)/feed-data.ts` con el copy exacto de la maqueta.
- Fecha del encabezado generada con `Intl.DateTimeFormat('es-AR')` en zona `America/Argentina/Buenos_Aires`.
- Tokens visuales (hex, radios, sombras, tipografías) replicados con Tailwind y valores arbitrarios.
- Test e2e de humo con Playwright y su `webServer`.

**Fuera del alcance (specs futuros):**

- `/crear-publicacion`, `/detalle-publicacion` y `/foto`: sus enlaces quedan inertes (texto sin navegación).
- Cualquier interactividad: hearts, comentarios, edición, publicar, autenticación real.
- Las 16 pantallas restantes de `references/pantallas/`.
- Persistencia, base de datos, API routes, estado global.
- Adaptación móvil: el layout es de escritorio, tal cual la maqueta.

## Modelo de datos

Nada se persiste; todo es constante de módulo.

```ts
export type PostKind = "achievement" | "activity" | "announcement";

export interface Post {
  id: string;
  kind: PostKind;
  authorName: string;      // "Mateo" | "Anuncio general"
  authorInitials: string;  // "M" | "" (announcement usa ícono de megáfono)
  publishedAt: string;     // "14:20"
  audience: string;        // "familia de Mateo" | "toda la sala"
  body: string;
  photoLabel?: string;     // "Foto · pintando con témperas"
  hearts: number;
  comments: number;
}

export const session = {
  teacherName: "Caro Giménez",
  initials: "C",
  role: "Maestra",
  room: "Sala Soles",
  childCount: 12,
} as const;
```

- `posts` contiene las 3 entradas de la maqueta con sus textos, horarios y contadores exactos (3/1, 5/2, 8/0).
- Los identificadores y valores de tipo van en inglés (`achievement`, `activity`, `announcement`); el copy visible va en español.
- La presentación por tipo de post vive en una tabla `PostKind → { label, tokens }` dentro de `post-card.tsx`: `achievement → "LOGRO"`, `activity → "ACTIVIDAD"`, `announcement → "ANUNCIO"`, junto con fondo del pill, color del texto y color del avatar.
- El menú (`navItems`) vive en `sidebar.tsx` porque asocia cada ruta a un ícono JSX; el sidebar es client component.

## Plan de implementación

1. Limpiar `app/globals.css`: quitar el bloque `prefers-color-scheme` y `Arial` del `body`; añadir `.font-body`, `.font-display` y los estilos de scrollbar de la maqueta. Ajustar `app/layout.tsx` (`lang="es"`, metadata "OpenDayCare"). Verificación: `npm run dev` sigue sirviendo `/` sin errores.
2. Crear `app/(daycare)/layout.tsx` con Fredoka (400–700) y Nunito (400–800) vía `next/font/google`, variables `--font-fredoka`/`--font-nunito`, y contenedor `font-body min-h-screen bg-[#F6ECDF] text-[#3F362E]`. Verificación: `/` compila.
3. Crear `app/(daycare)/feed-data.ts` con los tipos, `session` y los 3 `posts` copiados de la maqueta.
4. Crear `(shell)/layout.tsx` (`flex h-screen`, aside de `w-[248px]` vacío, `<main>` con `overflow-y-auto` y columna `max-w-[760px] px-10 pt-[34px]`) y mover `/` a `(shell)/page.tsx` con solo el encabezado (kicker, "Buenas, Caro", línea de niños); borrar `app/page.tsx`. Verificación: `/` muestra fondo crema y encabezado.
5. Crear `ComingSoon`, las páginas `(shell)/ninos|avisos|mi-cuenta` y `(daycare)/login` con layout propio centrado sobre `#FBF4EC`. Verificación: las 4 URLs responden con "Próximamente".
6. Implementar `sidebar.tsx` (marca, CTA, menú con íconos y activo por `usePathname`, bloque de usuaria, logout → `/login`) y montarlo en `(shell)/layout.tsx`. Verificación: el menú navega y "Feed" se resalta solo en `/`.
7. Crear `today-label.tsx` (client; `es-AR`, `America/Argentina/Buenos_Aires`, opciones `weekday: "long", day: "numeric", month: "short"`, `suppressHydrationWarning`) e integrarlo en el encabezado como `12 niños · martes 17 jun`.
8. Implementar `post-card.tsx` con la tabla `PostKind → { label, tokens }` y las tres variantes `achievement`, `activity`, `announcement` (incluido el placeholder de foto de `activity`), el divisor "PUBLICADO HOY" y el compositor "Compartí un momento…". Verificación: comparar `/` a 1440×900 contra `references/screenshots/feed.png`.
9. Añadir `baseURL` y `webServer` a `playwright.config.ts` y crear `tests/feed.spec.ts` (saludo, 3 tarjetas, pills LOGRO/ACTIVIDAD/ANUNCIO, navegación a `/ninos` y ausencia de sidebar en `/login`). Verificación: `npx playwright test tests/feed.spec.ts`.

## Criterios de aceptación

- [ ] `/` renderiza fondo `#F6ECDF`, sidebar de exactamente 248px `#FFFDF9` con borde derecho `#ECE0D0` y columna central de 760px.
- [ ] El encabezado muestra "GUARDERÍA · SALA SOLES", "Buenas, Caro" y "12 niños · " seguido de la fecha en español con formato `martes 17 jun`.
- [ ] Se ven exactamente 3 tarjetas con el copy, horarios, destinatarios y contadores de la maqueta (3/1, 5/2, 8/0).
- [ ] Los pills LOGRO, ACTIVIDAD y ANUNCIO usan los colores de la maqueta (`#CFEBD8`/`#3E9B6C`, `#C7E7F1`/`#2E89A6`, `#CCD8F4`/`#4E72C8`).
- [ ] `PostKind` solo admite `achievement`, `activity` y `announcement`; las etiquetas en español se resuelven en el mapa de presentación.
- [ ] "Nueva publicación", "Compartí un momento…", "Editar" y la tarjeta de foto no navegan ni provocan errores.
- [ ] Los enlaces del menú llevan a `/ninos`, `/avisos` y `/mi-cuenta`, que muestran "Próximamente" con sidebar.
- [ ] El enlace de cerrar sesión lleva a `/login`, que muestra "Próximamente" sin sidebar.
- [ ] "Feed" aparece resaltado únicamente en `/`.
- [ ] La consola del navegador no muestra errores ni warnings de hidratación en `/` y `/login`.
- [ ] `npm run lint`, `npx tsc --noEmit` y `npm run build` terminan sin errores.
- [ ] `npx playwright test tests/feed.spec.ts` pasa.

## Decisiones

- **Sí:** grupos de rutas `(daycare)/(shell)` para que `/login` tenga su propio chrome sin sidebar. Un layout no puede quitar el sidebar del padre; dos grupos sí.
- **Sí:** Tailwind con valores arbitrarios (`bg-[#FFFDF9]`, `text-[14.5px]`). Es el patrón del repo y evita introducir CSS Modules.
- **Sí:** datos estáticos tipados en `feed-data.ts`; el JSX solo renderiza.
- **Sí:** valores de `PostKind` en inglés (`achievement`, `activity`, `announcement`). Los textos visibles ("LOGRO", "ACTIVIDAD", "ANUNCIO") viven en el mapa de presentación, no en el modelo.
- **Sí:** Fredoka/Nunito con `next/font/google` aislados en `(daycare)/layout.tsx`; el layout raíz conserva Geist para no alterar el resto de la app.
- **Sí:** `TodayLabel` como client component. Con `cacheComponents`, `new Date()` en un server component rompe el prerender.
- **Sí:** fecha `es-AR` con zona `America/Argentina/Buenos_Aires` para que el formato no dependa del servidor.
- **Sí:** limpiar el dark mode y Arial de `globals.css`; el grupo pinta fondo y fuentes.
- **Sí:** Playwright con `webServer` porque no había `baseURL`; el `tests/example.spec.ts` existente no se toca y sigue apuntando a playwright.dev.
- **No:** adaptación móvil. Rompería la fidelidad pedida.
- **No:** CSS Modules o estilos inline portados.
- **No:** interactividad, autenticación o persistencia.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Diferencias de métricas con la maqueta (CDN de Google Fonts vs `next/font`) | Cargar los mismos pesos y comparar a 1440×900 contra `references/screenshots/feed.png`. |
| Desajuste de hidratación si se cruza la medianoche entre prerender y cliente | `TodayLabel` es client component y el span lleva `suppressHydrationWarning`. |
| Doble scroll en Windows (main con `overflow-y-auto` + sidebar fija) | El shell fija `h-screen` y solo `<main>` scrollea; verificar con rueda sobre sidebar y sobre el feed. |
| El CSS de scrollbar global afecta otras rutas | Selectores acotados a `::-webkit-scrollbar`; el resto de la app no usa scroll propio en este spec. |

## Qué **no** entra en este spec

- Crear publicación, detalle de publicación y visor de foto (enlaces inertes).
- Hearts, comentarios, edición y cualquier acción.
- Autenticación, base de datos o API.
- Resto de pantallas de `references/pantallas/` y versión móvil.
