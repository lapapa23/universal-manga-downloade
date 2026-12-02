### Universal Manga Downloader v3.3.3

Actualización (`PATCH` con mejoras funcionales, lector integrado y nuevo portal) que incorpora soporte para **MANGA Plus by SHUEISHA**, exportación nativa a **PDF multipágina**, **lector integrado** dentro de la aplicación, animaciones CRT/CMD optimizadas con soporte completo para `prefers-reduced-motion`, caché local de portadas, mejoras de selección/cola y correcciones de estabilidad.

**✨ Novedades**
- **Nuevo extractor para MANGA Plus by SHUEISHA (`mangaplus.shueisha.co.jp`, portal n.º 24)**:
  - Compatible con `https://mangaplus.shueisha.co.jp/updates` (listado de actualizaciones recientes), `/titles/<id>`, `/viewer/<id>`, `/` y `/manga_list/updated`.
  - Decodificador Protobuf binario integrado (`decodeMangaPlusResponse`) y soporte HTTP binario (`NodeHttpTransport::getBytes`).
- **Lector integrado (`ReaderModal.tsx` + `src-tauri/src/reader.rs`)**:
  - Permite abrir capítulos descargados directamente desde el Historial (`Leer`) navegando por capítulos y páginas locales (`list_readable_chapters`, `list_chapter_pages`, `read_chapter_page`) sin salir de la aplicación.
- **Exportación nativa a PDF multipágina (`src-tauri/src/export/pdf.rs`)**:
  - Nueva opción `pdf` en Configuración (`AppSettings`) mediante generación ISO 32000-1 (`create_pdf_archive`), verificación estructural (`verify_pdf_file`) y reanudación rápida en `downloader.rs`.
- **Portadas en caché, sinopsis y flujo rápido en Descargas y Cola**:
  - Vista previa de portada descargada en caché local (`fetch_series_cover` en `cache/covers`) y sinopsis colapsable en `src/components/DownloadView.tsx`.
  - Detección automática de enlaces compatibles en el portapapeles (`matchSupportedClipboardUrl`).
  - Selección rápida por rango mediante `Shift+Click`, botones **Invertir** y **Orden: Original / Recientes**.
  - Priorización de trabajos en cola (`prioritize_job`, `JobQueueGate::reserve_ticket`) y acciones masivas (**Pausar todo**, **Reanudar todo**, **Limpiar finalizados**).
- **Animaciones CRT/CMD accesibles**:
  - Nuevas transiciones de entrada, retícula SVG del retrato terminal, barrido visual en barra de progreso activa (`scaleX` GPU) y confirmación de copiado (`terminal.css`, `AnimeTerminalPortrait.tsx`, `BottomPanel.tsx`).

**🔧 Mejoras**
- Renderizado de progreso en `src/components/BottomPanel.tsx` migrado a `transform: scaleX(...)` acelerado por GPU en lugar de recalcular ancho CSS por fotograma.
- Migración automática de base de datos SQLite a `SCHEMA_VERSION = 2` (`src-tauri/src/db/mod.rs`) para persistir prioridad de trabajos en cola y rutas de portada en caché.
- Gestión de tickets en `JobQueueGate::reserve_ticket` (`commands.rs` y `downloader.rs`) para respetar prioridades altas al encolar o reanudar múltiples tareas.
- Sincronización consistente de versión **3.3.3** en interfaz React, worker Node y metadatos Windows/Tauri (`package.json`, `worker-extractors/package.json`, `Cargo.toml`, `tauri.conf.json`, `ipc.ts`, `App.tsx`).

**🐛 Correcciones**
- **Lector integrado (`ReaderModal.tsx`)**: preservación de la página actual mientras llegan eventos continuos de telemetría de descarga en segundo plano.
- **Caché de portadas (`HistoryView.tsx`)**: uso de referencia de portadas ya cargadas (`fetchedCoversRef`) evitando recargas redundantes cuando el historial recibe actualizaciones de telemetría.
- **Animaciones (`terminal.css` y `ui.spec.ts`)**: activación efectiva de clases de animación (`umd-brand-line1`, `umd-banner-sep`, `umd-svg-reticle`, etc.) respetando el modo sistema `prefers-reduced-motion`.
- **Auditoría e integridad PDF (`export/cbz.rs` y `downloader.rs`)**: `audit_archive_file` ahora inspecciona archivos `.pdf` con `verify_pdf_file` en lugar de intentar abrirlos como archivos ZIP.
- **Reanudación con espacios/portapapeles y rango decimal**: mejoras verificadas en `src/App.test.tsx` para rangos decimales, borradores numéricos editables y formato limpio de errores IPC.

**🌐 Extractores**
- **Añadido**: `mangaplus` (`MANGA Plus` — `mangaplus.shueisha.co.jp`, contenido `manga`, orden de lectura `rtl`/`vertical`).
- **Descifrado de páginas MANGA Plus**: envía cabeceras `Origin`, `Referer` y `plus-vw-token` (requerido por `jumpg-assets3.tokyo-cdn.com` para evitar HTTP `400`), reutilizando `decrypt_comicwalker` en `src-tauri/src/downloader.rs` con la clave hexadecimal XOR (`drmHash`) de cada página.
- **Capítulos restringidos**: los bloques intermedios de solo app/suscripción (`MiddleChapters` en `title_detailV4`) se marcan `isLocked: true` y devuelven `ACCESS_GATED` sin intentar eludir restricciones.
- **Compatibilidad total registrada**: **24/24** extractores listados en `ExtractorRegistry`, `DEFAULT_FALLBACK_SITES` (`src/ipc.ts`) y `healthcheck_site`.

**🔐 Seguridad**
- `NodeHttpTransport::getBytes` reutiliza `requestGetWithRetries`, validación SSRF (`validatePublicHttpUrl`), límites por host (`HostRateLimiter`) y política `robots.txt` antes de solicitar endpoints binarios o portadas.
- `fetch_series_cover` y `reader.rs` validan rutas locales y formatos de imagen (`mime_type_for_ext`, encabezados mágicos) antes de servir miniaturas o páginas a la interfaz.
- Sin publicación de credenciales, cookies, bases SQLite personales, registros `.log` ni archivos `.env`.

**🧪 Pruebas**
- `npm --prefix worker-extractors run typecheck`: OK (0 errores).
- `npm test` (`vitest run`): **19/19 pruebas aprobadas** (`worker`: **12/12** en `extractors.test.ts`, incluyendo decodificación Protobuf de MANGA Plus y verificación `24` sitios; `ui`: **7/7** en `App.test.tsx`).
- `cargo clippy --all-targets -- -D warnings`: **0 advertencias**.
- `cargo test`: **27/27 pruebas Rust aprobadas** (0 fallos, 0 ignoradas; incluye pruebas de `pdf`, `reader`, migración SQLite v2 y verificación de worker embebido con 24 sitios y módulo `mangaplus`).
- `npx playwright test --reporter=list`: **2/2 pruebas E2E aprobadas** (`ui.spec.ts`: vista principal con **24 sitios**, navegación 1–5, vista estrecha, modo normal y `prefers-reduced-motion`).
- Verificación en vivo contra MANGA Plus mediante `worker-bundle.cjs`:
  - `https://mangaplus.shueisha.co.jp/updates`: **121 capítulos** detectados (`MANGA Plus — Actualizaciones (ENG)`).
  - `extract_chapter_pages` + descarga CDN real + descifrado XOR: **21 páginas**, `plus-vw-token` presente, `drmHash` de 128 hex chars y página 1 (`445,818` bytes) descifrada a cabecera JPEG válida (`ffd8ffe000104a4649460001`).
  - `https://mangaplus.shueisha.co.jp/titles/100020` (*One Piece*): **6 capítulos gratuitos** (`isLocked: false`) y **2 marcadores de bloque intermedio (`MiddleChapters`) bloqueados** (`isLocked: true`).

**⚠️ Problemas conocidos**
- En MANGA Plus, los capítulos intermedios exclusivos de la app móvil o suscripción (`MiddleChapters`) permanecen bloqueados (`ACCESS_GATED`) y no se eluden ni descargan.
- En esta compilación v3.3.3 se verificó en vivo MANGA Plus; la batería externa `live_23_sites.mjs` completa sobre el resto de los 23 sitios pertenece al ciclo anterior (`v3.3.2`) y no se re-ejecutó en vivo durante este empaquetado.
- La edición portátil requiere Node.js 20+ (o `node\node.exe` junto al ejecutable) y WebView2 en Windows 10/11 x64; el respaldo dinámico con Playwright requiere `node_modules\playwright` y navegadores instalados.

**📦 Archivos y verificación SHA-256**
- `Universal Manga Downloader v3.3.3.exe` (`builds/Universal Manga Downloader.exe`) — Ejecutable Windows x64 (`28,141,568` bytes, `SHA-256`: `8a1bbe0aeb839bfdad5f1d74f47281ae2f9e81d695c54366bc33f15982744847`).
- `Universal-Manga-Downloader-v3.3.3-portable.zip` — Paquete portátil con `Universal Manga Downloader.exe` y `umd-portable.txt`.
- `Universal-Manga-Downloader-v3.3.3-source.zip` — Código fuente limpio y documentación (`CHANGELOG.md`, `docs/changelog/CHANGELOG-v3.3.3.md`, `LICENSE`, `TERMS.md`).
- `SHA256SUMS.txt` — Sumas SHA-256 de verificación para esta versión y anteriores.
