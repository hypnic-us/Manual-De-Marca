# Diseño — Manual de Marca (`Manual-De-Marca`)

Principios de arquitectura, contratos y diseño visual del código que **sí** se monta. No hay `CLAUDE.md`, `README.md` ni `DESIGN.md` previo. Si un archivo no montado o `styles/` discrepa de `App.tsx` + `index.css`, manda lo montado.

## Decisión de arquitectura

Front Vite + React 19, una página. Producción: imagen Docker (`node:22-slim`) que construye con `npm run build` y sirve `dist/` con Express (`server.js`). Cloud Run despliega `--source .` (`.github/workflows/deploy.yml`).

Capas:

| Pieza | Rol |
|---|---|
| `index.html` | Shell. Carga gtag, favicon remoto, `#root`, `/main.tsx`. `lang="en"`. |
| `main.tsx` | `createRoot` + `StrictMode` + `App` + `index.css` + `i18n`. |
| `App.tsx` | Header (logo + toggle ES/EN) y las siete secciones del manual. `MotionConfig reducedMotion="user"`. |
| `i18n.ts` | i18next + detector de idioma + recursos `en`/`es`. Fallback `en`. |
| `locales/en.json`, `locales/es.json` | Copy. Parte lo lee `t()`; parte del manual no las usa. |
| `index.css` | Tailwind v4 (`@import "tailwindcss"`) y tokens `@theme`. |
| `vite.config.ts` | React, Tailwind, `vite-plugin-singlefile`, alias `@` → raíz, `define` de `GEMINI_API_KEY`. |
| `server.js` | Express: `/health`, estáticos, fallback a `index.html`. |
| `Dockerfile` | Build con `npm ci` + `npm run build`; runtime `npm ci --omit=dev` + `node server.js`. |

`tsconfig.json`: `noEmit`, `jsx: react-jsx`, `moduleResolution: bundler`, alias `@/*`. `npm run lint` es `tsc --noEmit`.

## Superficies y contratos

Tres superficies HTTP en producción. No hay API de producto.

| Ruta | Quién llama | Credencial | Qué responde |
|---|---|---|---|
| `GET /health` | deploy / probes | ninguna | `{ ok: true, service: "manual-de-marca", ts }` |
| estáticos bajo `dist/` | el navegador | ninguna | archivos; `maxAge: "1h"` |
| `GET *` | el navegador | ninguna | `dist/index.html` (fallback SPA) |

Cloud Run se despliega con `--no-invoker-iam-check`: la URL es alcanzable sin IAM de invocación. No hay auth de aplicación.

Dev: `npm run dev` → Vite en `3000`. Preview del build de Vite: `npm run preview` (no pasa por `server.js`).

## Front montado

Orden en `Manual()`:

1. `Hero` — `#hero`
2. `Strategy` — `#strategy`
3. `Architecture` — `#architecture`
4. `VerbalIdentity` — `#verbal`
5. `Services` — `#services`
6. `Proof` — `#proof`
7. `VisualSystem` — `#visual`

`BackgroundTerrain` va detrás, `fixed`, `pointer-events-none`, `opacity-20`.

Componentes de apoyo montados: `Logo`.

## Front no montado (sigue en el árbol)

`Landing`, `Me`, `TopNav`, `Sidebar`, `CookieBanner`, `IntroAnimation`, `ProjectCaseStudy`, `SystemPage`, `FluorescentModel`, `FluorescentHeroModel`, `components/ui/*`, `data/projects.ts`.

`Landing.tsx` importa `./ui` y comenta `src/components/ui/`; esa ruta `src/` no existe. `react-router-dom`, `three`, `@react-three/*`, `lucide-react` y `@google/genai` están en `package.json` y no los usa el árbol montado.

## Identidad visual (código vivo)

Tokens en `index.css`:

| Token | Hex | Uso en `@theme` |
|---|---|---|
| ink | `#1A1A1A` | texto / neutro oscuro |
| ink-inverse | `#FFFFFF` | texto sobre superficies oscuras |
| stone | `#E8E4DF` | tarjetas |
| paper | `#F5F3F0` | fondo |
| white | `#FFFFFF` | |
| earth | `#C1440E` | único acento (Radiant Earth) |

Tipografía cargada en `index.css`: Playfair Display (`--font-serif`), Inter (`--font-sans`), JetBrains Mono (`--font-mono`).

`VisualSystem.tsx` muestra la misma paleta y el ratio «Neutros · 80%» / «Señal · 20% máx». El párrafo de esa sección dice que Radiant Earth no debe ser fondo dominante ni más del 20% de una composición. La escala de esa sección rotula «Helvetica»; el CSS vivo usa Inter. Manda `index.css` para lo que el navegador carga; el rótulo de la página es copy.

Principios que la propia página lista (`VisualSystem.tsx`, bloque «Hacer / No hacer»):

- Hacer: un campo de Radiant Atmosphere por composición; mezclar serif cursiva con sans regular; grano fino 4–6%; fotografía desaturada.
- No hacer: gradientes en bandas; más de un acento; glows en objetos o texto; drop shadows.

Esos principios son contenido del manual. El layout montado usa `rounded-full` en el header, `rounded-[2rem]` en tarjetas, `backdrop-blur-md` en el header, y el canvas de terreno. Un PR de UI se contrasta contra `index.css` y contra lo que `App.tsx` monta.

Logo: texto `JM` en serif italic, tracking `-0.06em`, punto en `text-earth` (`Logo.tsx`).

## Móvil 375 px y escritorio 1280 px

No hay evidencia versionada ni smoke de viewport.

Lo que el código sí declara:

- Header: padding `p-2 md:p-6` en el marco; rótulo del manual `hidden sm:block`.
- Hero: `text-4xl md:text-6xl lg:text-7xl`; grilla `grid-cols-1 md:grid-cols-12`.
- Strategy / Architecture / Services / Proof / Visual: misma grilla 1 → 12 columnas desde `md`.
- Proof: stats `grid-cols-2 md:grid-cols-4`; clientes `grid-cols-2 md:grid-cols-4`.
- `BackgroundTerrain` usa `window.innerWidth` / `innerHeight` y se redibuja en `resize`.

Un PR que cambie pantallas adjunta capturas antes y después a 375 px y 1280 px, solo con imágenes sintéticas o de prueba.

## Patrones de interacción

- **Idioma:** un botón. No hay menú. `i18n.ts` no configura `detection`; el default de `i18next-browser-languagedetector` cachea en `localStorage`.
- **Scroll:** la página es un documento largo. No hay nav de anclas montada. `main` tiene `scroll-smooth`.
- **Marquee:** logos en `VerbalIdentity`, `animate-marquee` (30 s, `index.css`), pausa al hover.
- **Reduced motion:** `MotionConfig reducedMotion="user"`. El canvas de `BackgroundTerrain` no consulta `prefers-reduced-motion`.
- **Selección de texto:** `selection:bg-earth selection:text-white`.

## Estados de carga, error y consentimiento

- No hay estados de carga de datos: el copy es local.
- No hay UI de error de red de producto.
- Consentimiento de cookies: componente escrito, no montado. gtag se carga igual (`index.html`).
- 404 de archivo: el fallback de `server.js` devuelve `index.html`.

## Accesibilidad y legibilidad

- El botón de idioma tiene `title` según el idioma actual.
- Las imágenes del marquee llevan `alt={name}` y `referrerPolicy="no-referrer"`.
- El canvas de fondo es decorativo (`pointer-events-none`); no tiene texto alternativo porque es un `<canvas>` sin `aria`.
- No hay skip link, ni `nav` de secciones, ni smoke de contraste.
- `index.html` fija `lang="en"` y no lo actualiza el toggle.

## Relación con otros documentos

| Documento | Qué norma |
|---|---|
| [`docs/PRODUCT.md`](PRODUCT.md) | Propósito, flujos, discrepancias. |
| [`docs/SECURITY.md`](SECURITY.md) | Modelo de amenazas y checks. |
| [`.claude/skills/verify/SKILL.md`](../.claude/skills/verify/SKILL.md) | Cómo verificar un PR. |
| `styles/amplify-style-prompt.md` | Prompt de estilo Amplify. No es el sistema vivo del manual. |

## Qué no cambia un PR de aplicación sin spec

- El contrato de `GET /health` y el fallback SPA.
- El hecho de que `main` dispara deploy.
- Los tokens de `index.css` y el orden de secciones de `App.tsx`, salvo spec aprobada.
- Montar de nuevo Router, cookies o Gemini: es producto nuevo, no un arreglo de diseño.
