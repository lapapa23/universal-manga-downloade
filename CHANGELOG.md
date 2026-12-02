# Historial de versiones — Universal Manga Downloader

## v3.3.4 (2026-12-02)

### Mini-parche de correcciones para MANGA Plus, Modo Lote PDF, Lector EPUB y UI
- **MANGA Plus (`mangaplus.ts`)**:
  - Etiquetado automático por idioma (`[ENG]`, `[ESP]`, `[PTB]`, `[FRA]`, `[IND]`, `[RUS]`, `[THA]`, `[DEU]`, `[ITA]`, `[VIE]`) en el feed `/updates` cuando mezcla idiomas y filtrado por idioma explícito con `?lang=esp` (u otro código compatible).
  - Compatibilidad ampliada para rutas `/main`, `/featured` y parámetro `?lang=ita`.
- **Descargas y Portapapeles (`DownloadView.tsx`)**:
  - Añadida la opción **PDF** en el selector de formato de **Modo Lote**.
  - Evitada la lectura repetida del portapapeles en cada pulsación de tecla (`urlInputRef`/`analyzedUrlRef`) y bloqueados envíos duplicados simultáneos al analizar (`analyzingRef` y deshabilitación de **"Pegar y analizar"**).
- **Lector integrado (`reader.rs`, `ReaderModal.tsx`) e Historial (`HistoryView.tsx`)**:
  - Soporte en el lector integrado para abrir capítulos exportados en **EPUB** además de carpetas y **CBZ/ZIP**, actualizando el texto de ayuda para PDF.
  - Deshabilitados los botones **Nuevos** y **CRC** mientras exista otra comprobación activa.
- **Portadas y empaquetado (`downloader.rs`)**:
  - Añadida cabecera `Origin` derivada junto a `Referer` al cachear portadas remotas en `fetch_cover_data_url`.
  - Release completo en GitHub con ejecutable Windows x64, paquete portátil ZIP, archivo fuente ZIP y sumas `SHA256SUMS.txt` (corrigiendo la ausencia de binarios en `v3.3.3`).

## v3.3.3 (2026-12-02)

### MANGA Plus by SHUEISHA, exportación PDF nativa, lector integrado y mejoras de UX
- **Nuevo extractor MANGA Plus (`mangaplus.shueisha.co.jp`, portal n.º 24)**:
  - Decodificador Protobuf binario propio (`decodeMangaPlusResponse`, `worker-extractors/src/sites/mangaplus.ts`) con transporte binario SSRF-safe `NodeHttpTransport::getBytes`.
  - Compatible con `https://mangaplus.shueisha.co.jp/updates` (listado de actualizaciones recientes), `/titles/<id>`, `/viewer/<id>`, `/` y `/manga_list/updated`.
  - Respeta capítulos restringidos a app o suscripción (`MiddleChapters`, marcados `isLocked: true` con error `ACCESS_GATED`) y envía `plus-vw-token` + clave hexadecimal XOR (`drmHash`) compartiendo `decrypt_comicwalker` en `src-tauri/src/downloader.rs`.
- **Lector integrado (`ReaderModal.tsx` + `src-tauri/src/reader.rs`)**: lectura directa desde la aplicación sobre capítulos descargados (CBZ, carpetas, EPUB/PDF compatibles) manteniendo la página activa ante actualizaciones de telemetría.
- **Exportación nativa a PDF multipágina (`src-tauri/src/export/pdf.rs`)**: generación ISO 32000-1 con `create_pdf_archive`, validación estructural (`verify_pdf_file` en `export/cbz.rs`) y reanudación rápida de archivos `.pdf` existentes en `downloader.rs`.
- **Productividad en selección y cola de descargas (`DownloadView.tsx`, `QueueView.tsx`, `commands.rs`)**:
  - Cache local de portadas con validación SSRF (`fetch_series_cover` bajo `cache/covers`), sinopsis colapsable y detección de URLs compatibles en el portapapeles (`matchSupportedClipboardUrl`).
  - Selección rápida por rango (`Shift+Click`), botones **Invertir** y **Orden: Original / Recientes**.
  - Priorización en caliente (`JobQueueGate::reserve_ticket` + `prioritize_job`) y controles masivos en cola (`pause_all_jobs`, `resume_all_jobs`, `clear_finished_jobs`).
- **Animaciones CRT/CMD accesibles (`terminal.css`, `AnimeTerminalPortrait.tsx`)**: transiciones de arranque, vistas, retícula e indicadores con soporte completo para `prefers-reduced-motion`.
- **Persistencia SQLite `SCHEMA_VERSION = 2` (`src-tauri/src/db/mod.rs`)** y sincronización de versión a **v3.3.3** en frontend, worker Node y binario Rust/Tauri.

## v3.3.2 (2026-12-01)

### Correcciones en extractores, verificación de portales y compatibilidad web
- **Verificación de portales (`healthcheck_site`)**: prioriza la resolución por `siteId` antes de `resolve(url)` y acota reintentos en Node (`12s`, `maxRetries: 2`) y margen en Rust (`26s`), resolviendo el fallo `UNSUPPORTED_SITE` que afectaba a 11 de los 23 portales al comprobar su página principal.
- **ManhuaPlus (Madara + Liliana `manhuaplus.top`)**: compatibilidad completa con `manhuaplus.top` (listado `#nt_listchapter` / `.list-chapter`, portada `.col-image img` y carga AJAX de páginas mediante `/ajax/image/list/chap/<id>?cache=0`), normalización de URLs de capítulos y `Referer` dinámico según dominio activo.
- **Resolución directa desde URLs de capítulo**:
  - **WeebCentral**: ignora `/series/random` de la barra de navegación y enlaces de redes sociales al resolver `/chapters/<id>`, manteniendo respaldo de capítulo único.
  - **DemonicScans**: resuelve URLs modernas `/title/<slug>/chapter/...` además de `/chaptered.php` hacia `/manga/<slug>`.
  - **NamiComi**: acepta URLs `/chapter/<id>` y obtiene la obra padre desde `api.namicomi.com`.
- **Reescritura de subdominios/espejos rotos o lentos y respaldo Madara AJAX**:
  - Normalización automática de host (`canonicalizeUrlHost`) para evitar subdominios `www.` sin servicio o espejos antiguos (`chapmanganato.gg` → `www.manganato.gg`, `tcbscans.me` / `www.tcbonepiecechapters.com` → `tcbonepiecechapters.com`, `www.rawkuma.net` → `rawkuma.net`, `www.rizzfables.com` → `rizzfables.com`, `www.tapas.io` → `tapas.io`, `www.comic-walker.com` → `comic-walker.com`, `www.namicomi.com` → `namicomi.com`, `www.manhuaplus.*` → raíz).
  - Priorización de dominios estables y rápidos en Kuaikan (`www.kuaikanmanhua.com`), WEBTOON (`www.webtoons.com`) y Dongman (`www.dongmanmanhua.cn`).
  - Soporte `POST /ajax/chapters/` (`parseMadaraSeriesWithAjax` + `postText` con validación SSRF y protección anti-bot) en extractores Madara cuando el listado no aparece en HTML estático.
- **Higiene del repositorio**: `.gitignore` ampliado para proteger `.env`, `.env.*`, `*.db`, `*.sqlite*`, `.DS_Store` y `Thumbs.db`.

## v3.3.1 (2026-11-30)

### Soporte multi-disco y portabilidad total
- **Detección inteligente de raíz de almacenamiento (`AppPaths::resolve_with_env`)**: funciona desde cualquier disco (`C:`, `D:`, `E:`, `F:`, USB o carpeta portátil) sin asumir `D:\`; verifica permisos de escritura y recurre automáticamente a `%LOCALAPPDATA%` si el ejecutable está en una carpeta protegida (ej. `Program Files`).
- **Auto-recuperación al cambiar de disco (`load_settings`)**: si `downloadDir` apuntaba a una unidad desconectada o movida entre PCs, reasigna automáticamente la ruta de descargas a la unidad activa sin errores de inicio.
- **Selector rápido de discos en Configuración (`list_available_drives`)**: enumera todas las unidades conectadas con espacio libre (`Disco C:`, `Disco D:`, `Disco E: (USB)`, etc.) para cambiar el destino en un clic además del selector de carpeta.
- **Importación histórica desde cualquier disco (`import_legacy_history`)**: busca automáticamente bibliotecas anteriores en todos los discos conectados o permite elegir cualquier carpeta manualmente (`Elegir carpeta`).
- **Worker y scripts portátiles sin rutas fijas**: rutas relativas al directorio actual en `build_release.cmd` / `run_dev.cmd` y mensajes dinámicos en `ExtractorRegistry` y la UI.

## v3.3.0 (2026-11-30)

### Correcciones y mejoras
- **Identificadores de capítulos estables (`ep_<hash>`)**: evita desfasar el seguimiento de reanudación cuando un sitio inserta capítulos intermedios (`0`, `.5`, extras), migrando automáticamente registros numéricos heredados en SQLite.
- **Integridad de descarga y reanudación HTTP `206`**:
  - Verifica `Content-Range`, `ETag` e `If-Range` (`ETag` / `Last-Modified`) antes de anexar fragmentos `.part`; reinicia limpio desde cero ante respuestas `416` o inconsistentes.
  - Evita empaquetar `.cbz`/`.zip`/`.epub` o marcar trabajos como completados si faltó alguna página.
  - Conserva el progreso en SQLite y telemetría al pausar, cancelar o fallar, aplicando correctamente `timeoutSecs` por petición.
- **Seguridad y extractores**:
  - Bloqueo SSRF ampliado (IPv4 `0.0.0.0/8`, `192.0.0.0/24`, `198.18.0.0/15`, IPv6 `::ffff:0:0:0/96`, NAT64 `64:ff9b::/96`, `2001:db8::/32`, `2001::/32`) y validación DNS asíncrona en Tauri.
  - Limpieza de cabeceras `Authorization`/`Cookie` en redirecciones entre orígenes, soporte RFC 9309 (`*` y `$`) en `robots.txt` y caché de registro/episodios acotada.
  - Escalado CSR automático a Playwright, soporte `descramble` en perfiles JSON personalizados y mejor tolerancia a errores en DemonicScans, MangaNato, MangaFreak, ZinManga y Naver Comic.
- **Interfaz y empaquetado**:
  - Formateo legible de errores IPC estructurados (`formatIpcError`), soporte de rangos decimales (`10.5`), edición fluida de campos numéricos y visualización simultánea de avisos en historial.
  - Búsqueda de `node\node.exe` portátil y reconstrucción EPUB al cambiar la cantidad de imágenes.

## v3.2.0 (2026-11-30)
- Endurecimiento SSRF, exportación EPUB de diseño fijo (RTL/LTR), telemetría en vivo y mejoras en la interfaz CMD.

## v3.1.0 (2026-11-28)
- Capítulos en paralelo, agrupación CBZ por volúmenes, conversión de imágenes, importación en lote y editor de perfiles JSON.
