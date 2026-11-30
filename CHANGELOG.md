# Historial de versiones — Universal Manga Downloader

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
