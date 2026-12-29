---
name: verify
description: Verificación de punta a punta de Manual-De-Marca antes de abrir o actualizar un PR. Corre los comandos reales del repo, adjunta la salida y deja la sección «Verificado / No verificado» en la descripción del PR.
---

# Verificar un cambio en Manual-De-Marca

Esta skill prepara la entrega de un PR en `hypnic-us/Manual-De-Marca`. El agente la corre **antes de abrir o actualizar** el PR.

**No reemplaza** el gate de HYPNIC: revisión por riesgo de `HYPNIC.US`, revisor independiente, VEREDICTO y sello. El autor **nunca** se auto-aprueba ni fusiona el PR. `main` dispara el deploy a Cloud Run en cada push (`.github/workflows/deploy.yml`).

## Cuándo usarla

Úsala al terminar el trabajo de la rama y otra vez si el diff cambia después. Un PR de solo documentación (estos cuatro archivos de diseño, `docs/`) corre el baseline liviano de abajo. Un cambio de aplicación corre además el build y, si toca pantallas, la evidencia visual.

## Principio

Una regla que nada verifica no es una regla. Cada afirmación de la descripción del PR tiene que poder contrastarse con la salida de un comando de este repo, o quedar marcada como no verificada.

Este repo **no** tiene `CLAUDE.md` ni `README.md`. Los comandos de abajo salen de `package.json`, el `Dockerfile` y `.github/workflows/deploy.yml`.

## Preparación

Desde la raíz del repo:

```bash
npm ci
```

`package.json` no declara `engines`. El `Dockerfile` de producción usa `node:22-slim`. No inventes una versión de Node de CI: este repo no tiene workflow de CI.

## Lo que corre hoy en CI

**No hay CI de pull request.** El único workflow es `.github/workflows/deploy.yml` («Deploy a Cloud Run»). Se dispara en `push` a `main` y en `workflow_dispatch`. **No** corre en `pull_request`.

Ese workflow **no** ejecuta `npm run lint`, `npm run build` ni tests. Sus pasos son:

1. `actions/checkout@v4`
2. Autenticación a Google Cloud por Workload Identity
3. `google-github-actions/setup-gcloud@v2`
4. `gcloud run deploy manual-de-marca --source . --project landing-juan-montoya --region us-central1 --no-invoker-iam-check --memory 512Mi --quiet`
5. Health: `curl -sf "$URL/health"` contra la URL del servicio

El `Dockerfile` sí corre `npm ci` y `npm run build` **dentro** del build de Cloud Run (`--source .`). Eso ocurre solo cuando el workflow de deploy corre, no en el PR.

Los dos últimos runs de ese workflow en `main` (`6fc072f` el 5 ago 2026 y `1318145` el 22 sep 2026) terminaron en `failure`. El run de `c282f4a` (11 jul 2026) terminó en `success`. Los logs del run de `1318145` ya no están disponibles (HTTP 410). No afirmes que producción está sana sin un health check nuevo.

## Lo que existe en `package.json` y hoy queda fuera de CI

Estos scripts son reales. Ningún workflow de este repo los corre en un PR. El agente los corre en local o en su VM **antes** de abrir el PR.

| Script | Comando real | Qué cubre | Cuándo correrlo |
|---|---|---|---|
| `npm run lint` | `tsc --noEmit` | Typecheck de los `.ts`/`.tsx` que alcanza `tsconfig.json`. **No** es ESLint: el repo no declara ESLint. | Siempre, antes de cualquier PR. |
| `npm run build` | `vite build` | Compila el front a `dist/`. `vite.config.ts` usa `vite-plugin-singlefile`. | Cambio de código, `index.html`, CSS, locales, `vite.config.ts` o `Dockerfile`. El `Dockerfile` lo corre en producción. |
| `npm run preview` | `vite preview` | Sirve el `dist/` de Vite. No usa `server.js`. | Solo para mirar el build de Vite. No es el servidor de producción. |
| `npm run dev` | `vite --port=3000 --host=0.0.0.0` | Servidor de desarrollo. | Desarrollo local. No es un check de PR. |
| `npm run clean` | `rm -rf dist` | Borra `dist/`. | Limpieza. No es un check de PR. |

Producción, después del build de la imagen:

```bash
node server.js
```

`server.js` escucha `PORT` (default `8080`), sirve `GET /health` → `{ ok: true, service: "manual-de-marca", ts }`, estáticos de `dist/` con `maxAge: "1h"`, y cualquier otra ruta cae a `dist/index.html`. `package.json` **no** declara script `start`.

No hay tests, smokes, `security-baseline` ni `typecheck` con otro nombre. No inventes `npm test`, `npm run typecheck` ni un `ci.yml` que este repo no tiene.

## Baseline según el tipo de cambio

1. **Siempre:** `npm run lint`.
2. **Siempre que haya código, assets de front o config de build:** `npm run build`.
3. **Cambio de `server.js` o `Dockerfile`:** además, `npm run build` y, si se puede en la VM, `node server.js` y `curl -sf http://127.0.0.1:8080/health`. Declara el resultado. No despliegues a Cloud Run «para probar».
4. **Solo documentación** (como el PR que introduce esta skill): `npm run lint`. El diff no toca aplicación; si no corres `npm run build`, decláralo en «No verificado».
5. **Pantallas / UI:** evidencia visual (sección siguiente) más `npm run lint` y `npm run build`. Recorre las secciones que el diff toca: `#hero`, `#strategy`, `#architecture`, `#verbal`, `#services`, `#proof`, `#visual`, y el botón ES/EN del header.

No inventes comandos. Si un script no está en `package.json`, en el `Dockerfile` o en `.github/workflows/deploy.yml`, no lo cites como check de este repo.

## Evidencia visual (cambios de pantallas)

Este repo **sí** tiene UI: una sola página, el manual de marca (`App.tsx`).

Adjunta capturas **antes y después** a **375 px** y **1280 px**.

Usa **únicamente imágenes sintéticas o de prueba**. Nunca fotos de clientes, de personas reales ni capturas con datos privados. El copy público del manual (nombres de marca, cifras que ya pinta `Proof.tsx`) puede aparecer en la captura de la página; no añadas fotos de personas ni dumps.

Hoy no hay carpeta `docs/evidencia/` ni smokes de viewport. Un PR de UI genera sus propias capturas.

## Descripción del PR

La descripción incluye:

1. Resumen del cambio.
2. Lista de comandos corridos, con la **salida real** (o un extracto fiel: comando, código de salida y las últimas líneas).
3. Sección explícita **«Verificado / No verificado»**:
   - **Verificado:** cada comando que corriste y pasó, más la evidencia visual si aplica, más el diff (`git diff --name-only`) si el alcance es cerrado.
   - **No verificado:** lo que no corriste, lo que este repo no tiene (CI de PR, tests, baseline), el deploy/`/health` de producción, y cualquier hueco.

Sin esa sección el PR no está listo para el gate.

## Lo que esta skill no hace

- No pide el gate, no emite VEREDICTO y no sella.
- No fusiona a `main`.
- No sustituye la revisión independiente ni la revisión por riesgo de `HYPNIC.US`.
- No autoriza secretos, fotos de clientes ni un `gcloud run deploy` «para probar».
- No afirma que el workflow de deploy esté verde: hay que mirar el run del commit.
