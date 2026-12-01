# Universal Manga Downloader v3.3.2

Fecha de lanzamiento: 2026-12-01  
Comparación desde la versión anterior: `v3.3.1` (`bc623c2`) → `v3.3.2`

## ✨ Novedades
- Soporte completo para **`manhuaplus.top` (tema Liliana)**: lectura de capítulos desde `#nt_listchapter` / `.list-chapter`, portada `.col-image img` y extracción de imágenes mediante `/ajax/image/list/chap/<CHAPTER_ID>?cache=0`.
- Soporte de **URLs de capítulos en NamiComi (`/chapter/<id>`)** resolviendo automáticamente la obra padre mediante `api.namicomi.com`.
- Método `postText` opcional en `NodeHttpTransport` y respaldo automático `parseMadaraSeriesWithAjax` (`POST /ajax/chapters/`) para portales WordPress Madara cuyo listado no viene incrustado en el HTML inicial.

## 🔧 Mejoras
- **Reescritura automática de hosts rotos, lentos o espejos retirados (`canonicalizeUrlHost`)**: convierte enlaces pegados con subdominios `www.` sin servicio o espejos antiguos al dominio operativo antes de realizar peticiones (`www.comic-walker.com` → `comic-walker.com`, `www.tapas.io` → `tapas.io`, `www.rawkuma.net` → `rawkuma.net`, `www.namicomi.com` → `namicomi.com`, `www.rizzfables.com` → `rizzfables.com`, `www.tcbonepiecechapters.com` / `tcbscans.me` → `tcbonepiecechapters.com`, `chapmanganato.gg` → `www.manganato.gg`, `www.manhuaplus.*` → raíz).
- **Prioridad de dominios rápidos/estables**: `www.kuaikanmanhua.com`, `www.webtoons.com` y `www.dongmanmanhua.cn` pasan a ser los dominios primarios en extractores y respaldo IPC (`src/ipc.ts`), evitando redirecciones o esperas largas en raíz.
- Ajustes de tiempos de espera en `healthcheck_site` (`12s` con `maxRetries: 2` en el worker y margen de `26s` en Rust `worker_client.rs`).
- Soporte del atributo `data-cdn` en `parseMadaraChapterPages`.

## 🐛 Correcciones
- **Fallo en "Verificar portales" (`healthcheck_site`)**: `worker-extractors/src/index.ts` ahora resuelve por `reg.getById(p.siteId)` tras validar la URL con `validatePublicHttpUrl`, corrigiendo el error `UNSUPPORTED_SITE` que afectaba a 11 de los 23 portales al comprobar su URL raíz (`/`).
- **WeebCentral (`/chapters/<id>`)**: ignora `/series/random` de la barra superior y enlaces externos para compartir al buscar la serie padre desde una URL de capítulo, con respaldo para capítulo individual.
- **DemonicScans (`/title/<slug>/chapter/...`)**: ahora resuelve también el formato moderno de capítulos (además de `/chaptered.php`) hacia `/manga/<slug>`.
- **ManhuaPlus**: `Referer` dinámico según origen activo (`manhuaplus.com` o `manhuaplus.top`) y filtrado de marcadores temporales `/themes/` (`Loading.gif` / `share.jpg`).

## 🌐 Extractores
- **Corregidos y ampliados**: `manhuaplus`, `weebcentral`, `demonicscans`, `namicomi`, `kuaikan`, `webtoon`, `dongman`, `comicwalker`, `tapas`, `rawkuma`, `rizzfables`, `manganato`, `tcbscans`, `mangaread`, `mangadistrict`, `zinmanga`, `dynasty`, `mangapill`, `vortexscans`.
- **Compatibilidad comprobada en vivo**: **23/23** portales verificados con `healthcheck_site` (entre `163 ms` y `3734 ms`) y **23/23** verificados extrayendo serie + capítulos + páginas mediante `scripts/live_23_sites.mjs`.

## 🔐 Seguridad
- `postText` en `NodeHttpTransport` aplica validación SSRF (`validatePublicHttpUrl`), limpieza de cabeceras sensibles en redirecciones entre orígenes, `robots.txt` opcional y detección anti-bot / Cloudflare (`ACCESS_GATED` sin elusión automática).
- `.gitignore` reforzado con reglas explícitas para `.env`, `.env.*`, `*.db`, `*.sqlite*`, `.DS_Store` y `Thumbs.db`.

## 🧪 Pruebas
- `npm --prefix worker-extractors run typecheck`: OK.
- `npm test` (`vitest run`): **16/16 pruebas aprobadas** (`11` de extractores/worker incluyendo casos de regresión para Liliana, WeebCentral, DemonicScans, NamiComi, Madara AJAX, `healthcheck_site` 23/23 y hosts + `5` de UI).
- `npx playwright test --reporter=list`: **1/1 E2E aprobada**.
- `cargo clippy --all-targets -- -D warnings`: **0 advertencias**.
- `cargo test`: **23/23 pruebas Rust aprobadas**.
- `node scripts/live_23_sites.mjs`: **23/23 sitios verificados** con capítulos y páginas reales.

## ⚠️ Problemas conocidos
- Los capítulos marcados como de pago, anticipo o restringidos por región (`ACCESS_GATED` / bloqueo Cloudflare o cuenta) no se eluden ni se descargan; se informan correctamente en el estado del capítulo o error.
- Si `Universal Manga Downloader.exe` está abierto en Windows al compilar `build_release.cmd`, Windows bloquea la sobrescritura de ese archivo mientras el proceso siga activo.
- Sitios chinos o coreanos (`dongmanmanhua.cn`, `webtoons.com`, `namicomi.com`) pueden sufrir variaciones puntuales de latencia según el nodo CDN.

## 📦 Archivos
- Código fuente en el repositorio (`app/`) con etiquetas SemVer ordenadas desde `v3.0.0-phase6` hasta `v3.3.1` y preparación de `v3.3.2`.
- Binario compilado para Windows x64, paquete portátil ZIP y sumas `SHA256SUMS.txt` disponibles en la sección de artefactos del lanzamiento en GitHub Release `v3.3.2`.
