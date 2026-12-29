# Producto — Manual de Marca (`Manual-De-Marca`)

Principios de producto consolidados desde el código y la config reales de este repo. **No hay `CLAUDE.md` ni `README.md`.** Si un comentario, un locale o un componente no montado discrepa del árbol que `App.tsx` pinta, manda el código montado y se anota la discrepancia.

## Propósito

Sitio estático de una sola página: el **manual de marca** de Juan Manuel Montoya (marca visible `JM.`). El visitante lee propósito, arquitectura de registros, voz, servicios, prueba y sistema visual, y cambia el idioma entre español e inglés.

El commit `c282f4a` («Trim to brand manual only») dejó solo este manual: se recortaron la landing de portafolio, los casos de proyecto y el formulario de contacto. Esos archivos siguen en el árbol, pero `main.tsx` monta solo `App`.

Producción prevista: Cloud Run `manual-de-marca`, proyecto GCP `landing-juan-montoya`, región `us-central1` (`.github/workflows/deploy.yml`). El workflow corre en cada push a `main`. Los dos últimos runs en `main` fallaron; este documento no afirma la URL viva ni que `/health` responda hoy.

`package.json` se llama `react-example`, `private: true`, `version` `0.0.0`. El `<title>` de `index.html` es `Manual de Marca | JM.`. `server.js` identifica el servicio como `manual-de-marca`.

## Usuarios y flujos principales

### Visitante del manual

1. Abre `/`. Express (producción) o Vite (dev) entrega `index.html`. React monta `App` (`main.tsx`).
2. Ve el header sticky: logo `JM.` (`components/Logo.tsx`) y, desde `sm`, el rótulo «Manual de Marca» / «Brand Manual».
3. Recorre, en este orden (`App.tsx`): `#hero`, `#strategy`, `#architecture`, `#verbal`, `#services`, `#proof`, `#visual`.
4. Cambia idioma con el botón del header: si `i18n.language === 'en'` pasa a `es`; si no, pasa a `en`. El botón muestra `ES` o `EN`.
5. No hay menú de anclas montado, ni rutas de React Router, ni formulario, ni login.

Idioma inicial: `i18n.ts` usa `i18next-browser-languagedetector` y `fallbackLng: 'en'`. `index.html` declara `<html lang="en">`. Varias piezas comparan `i18n.language === 'es'` de forma estricta (`App.tsx` header, `Hero`, `Services`, `Proof`, `VerbalIdentity`, `VisualSystem`, `Strategy`).

### Contenido que la página sí pinta

- **Hero** (`Hero.tsx`): claim «Las marcas se experimentan, no solo se ven.» / «Brands are experienced, not just seen.», «Brand OS V4.0», lista de oficios, fondo con `Logo` y un rombo `bg-earth`.
- **Strategy** (`Strategy.tsx`): propósito, diferenciador, historia, círculo dorado Why/How/What, frases ancla, eslogan, elevator line, arquetipos Explorer · Ruler.
- **Architecture** (`Architecture.tsx`): dos registros, B2B (Juan Manuel Montoya) y B2C (Juan Montoya), naming y la regla de no compartir copy literal entre canales. Textos en `locales/*.json` → `architecture.*`.
- **VerbalIdentity** (`VerbalIdentity.tsx`): eslogan, elevator, tono, palabras/frases/formatos prohibidos, filtro antes de publicar, marquee de seis logos (L'OREAL, Yamaha, Chevignon, TUGO, Leonisa, Alfa) desde Firebase Storage.
- **Services** (`Services.tsx`): Amplify, Echo, Stage, con copy **hardcodeado** en el componente (español e inglés), más audiencia y seis mercados.
- **Proof** (`Proof.tsx`): cuatro cifras y once clientes. Copy hardcodeado. Las cifras son contenido de marca en la página; este documento no las verifica fuera del código.
- **VisualSystem** (`VisualSystem.tsx`): paleta, ratio 80/20, escala tipográfica, tres sistemas gráficos, lista Hacer / No hacer.

Fondo persistente: `BackgroundTerrain` (canvas de puntos, parallax con el ratón y el scroll). `MotionConfig reducedMotion="user"` envuelve la app.

### Lo que el visitante no puede hacer hoy

- Abrir `/me`, casos de proyecto o páginas de sistema: no hay `BrowserRouter` ni rutas.
- Aceptar o rechazar cookies: `CookieBanner.tsx` existe y escribe `localStorage['cookie-consent']`, pero `App.tsx` no lo monta.
- Ver el portafolio de `data/projects.ts`: solo lo importan `Landing.tsx` y `ProjectCaseStudy.tsx`, que no están montados.
- Enviar un formulario o autenticarse: no hay API de aplicación. El único endpoint propio es `GET /health`.

## Reglas de negocio clave (las que el código aplica)

- **Una página, un manual.** `App.tsx` no importa `Landing`, `Me`, `TopNav`, `Sidebar`, `CookieBanner` ni las rutas de casos.
- **Dos idiomas.** Recursos `en` y `es` en `locales/`. Fallback `en`.
- **Copy mixto.** Unas secciones leen `t('…')` (`Hero` en parte, `Strategy`, `Architecture`, títulos de `Services`). Otras ignoran `locales` y ramifican por `i18n.language === 'es'` (`Services` cuerpo, `VerbalIdentity`, `Proof`, `VisualSystem`).
- **Marca visible.** Logo textual `JM.` con el punto en `--color-earth`. Paleta en `index.css`.
- **Sin backend de producto.** `server.js` es un servidor de estáticos + health + fallback SPA.
- **Deploy.** Push a `main` → Cloud Run. El PR no despliega.

## Límites que el repo declara

| Superficie | Límite | Dónde |
|---|---|---|
| Puerto de producción | `PORT` default `8080` | `server.js` |
| Caché de estáticos | `maxAge: "1h"` | `server.js` |
| Memoria Cloud Run | `--memory 512Mi` | `.github/workflows/deploy.yml` |
| Invocación Cloud Run | `--no-invoker-iam-check` | mismo workflow |
| Dev server | puerto `3000`, host `0.0.0.0` | `package.json` script `dev` |
| Ancho del layout | `max-w-[1600px]` el marco; `max-w-6xl` el manual | `App.tsx` |

No hay rate limit, cupo, ni tamaño máximo de body: no hay POST de aplicación.

## Fuera de alcance

- Landing de portafolio, casos, página `Me`, intro 3D, modelos fluorescentes: archivos presentes, no montados.
- `styles/amplify-*`: guía de estilo AWS Amplify. El front vivo no la importa. `tailwind.amplify-config.js` apunta a `./src/**/*`, y **no existe** carpeta `src/` en `main`.
- Reactivar Router, cookies o Gemini: sería cambio de producto, no de este PR de diseño.
- Verificar las cifras de `Proof.tsx` o la historia de `strategy.story` contra fuentes externas.
- Infra, IAM, secretos y el arreglo del deploy fallido: decisión de un dueño; este PR no toca workflows.

## Discrepancias docs ↔ código (manda el código)

| Tema | Lo que un lector podría asumir | Código en `main` |
|---|---|---|
| Documentación previa | Hay README o CLAUDE.md | No existen |
| Nombre del paquete | El repo se llama Manual-De-Marca | `package.json` → `"name": "react-example"` |
| Alcance de la app | Portafolio + manual (quedan `Landing`, `Me`, `projects.ts`, locales `me`/`work`/`landing`/`systems`) | `main.tsx` → solo `App`, una página |
| Navegación | Sidebar o TopNav con anclas | Header mínimo en `App.tsx`; `Sidebar`/`TopNav` no montados |
| Numeración de secciones | Orden 01…05 coherente | `strategy.purpose` = `01`; `strategy.golden` = `02`; `architecture.title` = `02`; `VerbalIdentity` pinta `03`; `services.title` = `04`; `Proof` pinta `05`; `VisualSystem` pinta `02`/`03`/`04`/`05` otra vez. `locales.verbal.title` dice `04`, pero `VerbalIdentity` no usa esa clave |
| Tipografía de la escala | «Helvetica» en `VisualSystem.tsx` | `index.css` carga Inter, JetBrains Mono y Playfair Display; `--font-sans` es Inter |
| Cookies | Hay banner y consentimiento | `CookieBanner` no montado; `index.html` carga gtag al abrir |
| Gemini | El paquete `@google/genai` implica llamadas | Ningún `.ts`/`.tsx` importa `@google/genai`. Solo `vite.config.ts` inyecta `process.env.GEMINI_API_KEY` |
| Estilo Amplify | Es el sistema visual del sitio | Tokens vivos: `index.css`. `styles/` no entra al bundle de `App` |
| Idioma `es-*` | El detector deja español | Comparaciones `=== 'es'`; un código `es-CO` no entra en esa rama |
| Producción | El último push a `main` está desplegado | Runs de deploy de `6fc072f` y `1318145`: `failure` |

## Restricciones de producto para agentes

- Cero fotos de clientes o de personas reales en repo, fixtures, capturas de PR o logs.
- Rama feature; nunca push directo a `main`.
- Un PR de este repo no se auto-aprueba ni se fusiona: gate HYPNIC (revisión por riesgo de `HYPNIC.US`, revisor independiente, VEREDICTO y sello).
- No inventes scripts, tests ni un CI de PR que este repo no tiene.
