### Universal Manga Downloader v3.3.4

Mini-parche (`PATCH`) sobre `v3.3.3` enfocado en corregir los errores detectados en MANGA Plus, Modo Lote, el lector integrado para EPUB, la lectura excesiva del portapapeles, el pool DNS en la comprobación de portales y el empaquetado completo del Release en GitHub.

**✨ Novedades**
- **Compatibilidad ampliada en MANGA Plus (`mangaplus.shueisha.co.jp`)**:
  - Soporte directo para las rutas `/main` y `/featured` además de `/updates`, `/`, `/manga_list/updated`, `/titles/<id>` y `/viewer/<id>`.
  - Etiquetado automático de idioma (`[ENG]`, `[ESP]`, `[PTB]`, `[FRA]`, `[IND]`, `[RUS]`, `[THA]`, `[DEU]`, `[ITA]`, `[VIE]`) cuando el feed `/updates` mezcla ediciones de varios idiomas, más soporte para `?lang=ita`.
  - Filtrado por idioma al usar parámetros explícitos como `https://mangaplus.shueisha.co.jp/updates?lang=esp`.
- **Lectura integrada de EPUB (`src-tauri/src/reader.rs`)**:
  - `resolve_chapter_source` ahora abre archivos `.epub` directamente en el modal de lectura (`ReaderModal.tsx`), excluyendo `cover.*` cuando hay páginas de contenido.
- **Formato PDF en Modo Lote (`src/components/DownloadView.tsx`)**:
  - Añadida la opción `pdf` en el selector de formato de **Modo Lote**, alineándola con **Configuración** y modo de enlace único.

**🔧 Mejoras**
- **Portapapeles sin sobrecarga al escribir (`DownloadView.tsx`)**: `urlInputRef` y `analyzedUrlRef` evitan llamadas repetidas a `navigator.clipboard.readText()` en cada tecla mientras se mantiene la detección al cargar los portales (`sites.length > 0`) y al recuperar foco.
- **Cabecera `Origin` en descarga de portadas (`src-tauri/src/downloader.rs`)**: `fetch_cover_data_url` envía `Origin` derivado del `Referer` además de `Referer` para CDNs estrictos.
- **Estabilidad de pruebas en Windows (`extractors.test.ts`)**: `healthcheck_site` agrupa en lotes de 4 para evitar saturar el pool DNS de libuv (`UV_THREADPOOL_SIZE = 4`) bajo pruebas paralelas.

**🐛 Correcciones**
- **Protección contra doble análisis simultáneo (`DownloadView.tsx`)**: bloqueo mediante `analyzingRef` en `runAnalyzeUrl` y deshabilitación de **"Pegar y analizar"** mientras `analyzing` está activo, evitando ráfagas repetidas de `analyze_url`.
- **Botones concurrentes en Historial (`HistoryView.tsx`)**: los botones `Nuevos` y `CRC` de cada fila se deshabilitan cuando hay cualquier verificación o escaneo masivo en curso (`checkingId !== null || checkingAll`).
- **Selector de Modo Lote (`DownloadView.tsx`)**: corregido el cast de tipo e incorporada `<option value="pdf">PDF</option>` que faltaba en `v3.3.3`.
- **Release incompleto de `v3.3.3` en GitHub**: esta actualización incluye de nuevo el paquete completo con ejecutable Windows x64, paquete portátil ZIP, código fuente limpio y `SHA256SUMS.txt`.

**🌐 Extractores**
- **Actualizado**: `mangaplus` (`MANGA Plus` — **24/24** extractores activos y verificados).
- Mantiene compatibilidad verificada en vivo para `/updates` (116 capítulos multiidioma etiquetados), `/updates?lang=esp` (18 capítulos en español), `/main`, `/featured` y `/titles/200181` (24 capítulos).

**🔐 Seguridad**
- Mantiene validación SSRF IPv4/IPv6 (`validatePublicHttpUrl`), límites de tamaño en lector y caché de portadas, respeto a `robots.txt` y bloqueo `ACCESS_GATED` sobre `MiddleChapters` de MANGA Plus.
- Repositorio y `.zip` de código fuente libres de secretos, `.env*`, bases `.db`/`.sqlite*`, registros `.log` y archivos compilados.

**🧪 Pruebas**
- `npm --prefix worker-extractors run typecheck`: OK.
- `npm test` (`vitest run`): **20/20 pruebas aprobadas** (`worker`: 12/12 en `extractors.test.ts`; `ui`: 8/8 en `App.test.tsx`, incluyendo prueba de formato PDF en lote, bloqueo de doble análisis y no lectura del portapapeles al teclear).
- `cargo clippy --all-targets -- -D warnings`: **0 advertencias**.
- `cargo test`: **28/28 pruebas Rust aprobadas** (0 fallos, 0 ignoradas; incluye `test_reader_reads_epub_archive_pages`).
- `npx playwright test --reporter=list`: **2/2 pruebas E2E aprobadas** (`ui.spec.ts`, `42.2s`).
- Verificación en vivo de MANGA Plus (`worker-bundle.cjs`): `/updates` (**116** capítulos etiquetados), `/updates?lang=esp` (**18** capítulos ESP), `/main` (**116**), `/featured` (**116**) y `/titles/200181` (**24** capítulos).
- `build_release.cmd`: compilado sin errores (`Universal Manga Downloader.exe`, `28,205,568` bytes, `FileVersion: 3.3.4`, `SHA-256`: `21262269e06215fa20485c84813444445fbd947d7d310cbe2b5d7bc0ba7cd8c2`).

**⚠️ Problemas conocidos**
- En MANGA Plus los capítulos exclusivos de la app móvil o suscripción (`MiddleChapters`) permanecen bloqueados (`ACCESS_GATED`) y no se descargan.
- Los libros exportados exclusivamente en `.pdf` (sin carpeta `capitulos/` ni CBZ/ZIP/EPUB) no se renderizan dentro del lector modal y deben abrirse con **Abrir** / visor PDF externo.
- La edición portátil requiere Node.js 20+ (o `node\node.exe` junto al ejecutable) y WebView2 en Windows 10/11 x64.

**📦 Archivos y verificación SHA-256**
- `Universal Manga Downloader v3.3.4.exe` (`builds/Universal Manga Downloader.exe`) — Ejecutable Windows x64 (`28,205,568` bytes, `SHA-256`: `21262269e06215fa20485c84813444445fbd947d7d310cbe2b5d7bc0ba7cd8c2`).
- `Universal-Manga-Downloader-v3.3.4-portable.zip` — Paquete portátil con `Universal Manga Downloader.exe` + `umd-portable.txt`.
- `Universal-Manga-Downloader-v3.3.4-source.zip` — Código fuente limpio y documentación (`CHANGELOG.md`, `docs/changelog/CHANGELOG-v3.3.4.md`, `README.md`, `LICENSE`, `TERMS.md`).
- `SHA256SUMS.txt` — Sumas SHA-256 de verificación para esta versión y anteriores.
