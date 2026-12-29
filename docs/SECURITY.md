# Seguridad — `Manual-De-Marca`

Principios y modelo de amenazas para que un agente sepa qué proteger. Ni conservadurismo de más en cambios inocuos, ni saltarse riesgos reales.

Principio HYPNIC: **una regla que nada verifica no es una regla.** Cada fila cita el check que ya existe. Si hoy no corre en CI, se marca **propuesto para fase siguiente**. Este repo **no tiene CI de PR**, no tiene tests y no tiene `scripts/security-baseline.sh`.

Único workflow: `.github/workflows/deploy.yml` (push a `main` y `workflow_dispatch`). Comprueba `/health` **después** de un deploy, no en el PR.

Cero secretos y cero datos de clientes en este documento. Los identificadores públicos que ya están en el código (measurement ID de GA, proyecto GCP, nombre del servicio) se citan solo cuando hace falta localizar el riesgo.

## Qué no es una amenaza aquí

- Cambiar copy del manual, tokens de `index.css` o una sección montada, sin tocar `vite.config.ts`, `index.html`, `server.js`, el `Dockerfile` ni el workflow.
- Documentación (`docs/`, esta skill) sin secretos en el diff.
- Componentes no montados que no entran al bundle de `main.tsx` → `App`. Vite no empaqueta un módulo que nadie importa.

Esas cosas igual pasan `npm run lint`. No exigen reabrir el modelo de amenazas entero.

## Modelo de amenazas

Activos: el bundle público del manual, la URL de Cloud Run, la identidad de deploy (Workload Identity), el measurement ID de analítica, URLs de Firebase Storage ya publicadas en el código, y cualquier `GEMINI_API_KEY` que alguien inyecte en el build.

Atacantes típicos: visitante anónimo de la URL pública; quien abre un PR contra este repo **público**; quien logre que el build de Vite reciba un secreto; quien abuse de `--no-invoker-iam-check`.

El repo es **público** (`hypnic-us/Manual-De-Marca`). Lo que está en `main` es legible sin autenticación.

### 1. Secretos en el cliente y en el repo

**Reglas**

- Ninguna API key, token de deploy ni `.env` entra al repo. `.gitignore` cubre `.env` y `.env.local`.
- `vite.config.ts` hace `loadEnv` y `define: { 'process.env.GEMINI_API_KEY': JSON.stringify(env.GEMINI_API_KEY) }`. Si esa variable existe en el entorno del `vite build`, el valor queda en el JavaScript que descarga el navegador.
- Ningún archivo montado lee `GEMINI_API_KEY` ni importa `@google/genai`. El riesgo es el `define`, no una llamada actual.
- `dotenv` está en `dependencies` y ningún `.js`/`.ts`/`.tsx` del árbol lo importa.
- El workflow de deploy no pasa `--set-secrets` ni variables de Gemini.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| `.env` fuera de git | `.gitignore` | no hay CI de PR — **propuesto para fase siguiente** |
| Typecheck no introduce un uso nuevo sin que `tsc` vea el árbol | `npm run lint` | no hay CI de PR — el agente lo corre en local |
| El bundle de producción no incluye un secreto | no hay check | **propuesto para fase siguiente** (buscar `GEMINI_API_KEY` / patrones de key en `dist/` tras `npm run build`) |
| Secret scanning de GitHub | desactivado en el repo | **propuesto para fase siguiente** |

### 2. Superficie pública de Cloud Run

**Reglas**

- El servicio se publica con `--no-invoker-iam-check`. Cualquiera puede pedir `/`, `/health` y el fallback SPA.
- `/health` no autentica y no lee secretos. Devuelve `ok`, `service` y `ts`.
- `server.js` no define CSP, HSTS, `X-Frame-Options` ni rate limit.
- No hay rutas mutadoras ni body parser. El riesgo de abuso es disponibilidad y scraping, no un POST de aplicación.
- El health del workflow (`curl -sf "$URL/health"`) solo corre si el deploy termina bien.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| `/health` responde tras deploy | paso «Verificar health» de `deploy.yml` | no (solo post-deploy en `main`) |
| El proceso local sirve health | `node server.js` + `curl` (manual) | **propuesto para fase siguiente** |
| Cabeceras de seguridad | no existen en `server.js` | **propuesto para fase siguiente** |

### 3. Analítica y consentimiento

**Reglas**

- `index.html` carga `https://www.googletagmanager.com/gtag/js` y llama `gtag('config', …)` al abrir la página. No hay condición de consentimiento.
- `CookieBanner.tsx` podría guardar `accepted` / `declined` en `localStorage`, pero `App.tsx` no lo monta. Rechazar cookies hoy no es un flujo vivo.
- `vite-env.d.ts` declara `VITE_GA_MEASUREMENT_ID`; `index.html` no lee esa variable: el ID está escrito en el HTML.
- No hay política de datos ni texto de Ley 1581 en el árbol montado.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| gtag no carga antes del consentimiento | hoy **sí carga** al abrir; no hay check que lo impida | **propuesto para fase siguiente** |
| Banner montado y gtag gateado | `CookieBanner` no está en `App.tsx` | **propuesto para fase siguiente** |

### 4. Contenido de terceros y URLs remotas

**Reglas**

- El marquee de `VerbalIdentity.tsx` y el favicon de `index.html` cargan Firebase Storage. `data/projects.ts` (no montado) apunta a Firebase y a Unsplash.
- Esas URLs son públicas y ya están en el repo público. No se copian tokens en este documento.
- `index.css` pide fuentes a `fonts.googleapis.com`.
- El front montado no hace `fetch` a APIs propias ni a Gemini.
- `server.js` no descarga URLs de cliente: no hay superficie SSRF de aplicación.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| El visitante solo ve orígenes que el código declara | revisión del diff de `index.html`, `VerbalIdentity.tsx`, `index.css` | no hay CI de PR |
| Allowlist / SRI de scripts de terceros | no existe | **propuesto para fase siguiente** |
| SSRF | no hay fetch de servidor a URL de usuario | no aplica hoy |

### 5. Cadena de deploy

**Reglas**

- Auth del workflow: Workload Identity (`id-token: write`, `contents: read`). No hay JSON de SA en el repo.
- `concurrency: deploy-prod`, `cancel-in-progress: false`.
- Push a `main` despliega. Un merge accidental publica.
- El `Dockerfile` corre `npm ci` (incluye devDependencies en la etapa de build) y `npm run build`. El runtime reinstala con `--omit=dev`.
- Los dos últimos deploys de `main` fallaron. Un health viejo no prueba el commit actual.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| El workflow no corre en PRs | lectura de `deploy.yml` (`on.push.branches: [main]`) | el PR no dispara deploy |
| Health post-deploy | paso del workflow, solo si el deploy pasa | no en el PR |
| Imagen construye | `Dockerfile` `RUN npm run build` | solo dentro del deploy |
| `npm run lint` / `npm run build` en el PR | no están en ningún workflow | **propuesto para fase siguiente** |

### 6. Datos personales y material de clientes

**Reglas**

- El manual publica nombres de marca y cifras de copy (`Proof.tsx`, `Strategy.tsx`). Eso es contenido de la página, ya público.
- No hay fotos de personas en el árbol montado. El marquee usa logos.
- `data/projects.ts` describe casos (L'OREAL y otros) con métricas de copy; no está montado.
- Cero fotos de clientes, dumps o PII en PRs, capturas o logs.
- Capturas de UI: solo sintéticas o de prueba; la página pública puede verse, sin añadir material privado.

**Qué lo verifica hoy**

| Regla | Check | ¿CI de PR? |
|---|---|---|
| No hay upload ni storage de fotos de visitantes | lectura de `App.tsx` y `server.js` | no hay CI de PR |
| Prohibición de fotos reales en el repo | revisión humana | **propuesto para fase siguiente** |

## Baseline SEC

Este repo **no** tiene `scripts/security-baseline.sh` ni `.security-baseline-ignore`. No se citan IDs SEC001–SEC016 como checks vivos.

Checks reales que un agente puede correr hoy:

| Check | Comando | ¿CI de PR? |
|---|---|---|
| Typecheck | `npm run lint` | no |
| Build de producción del front | `npm run build` | no (sí dentro del `Dockerfile` en deploy) |
| Health local | `node server.js` y `curl -sf http://127.0.0.1:${PORT:-8080}/health` | no |
| Health de producción | paso del workflow, post-deploy | no |

## Cómo usar este documento en un PR

1. Identifica qué amenazas toca el diff (secretos/`vite.config.ts`, `index.html`/gtag, `server.js`, Dockerfile/deploy, terceros, UI).
2. Corre `npm run lint` siempre; `npm run build` si hay código o config de front. Si tocas `server.js`, prueba `/health` en local.
3. En la descripción: «Verificado / No verificado», con salida real.
4. No pegues secretos, `.env`, tokens de Storage ni fotos de clientes.
5. Esta verificación no sustituye el gate HYPNIC (revisión por riesgo de `HYPNIC.US`, VEREDICTO y sello). Nadie se auto-aprueba ni fusiona.
