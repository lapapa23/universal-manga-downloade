# Universal Manga Downloader v3.3.3

Aplicación de escritorio para Windows (Tauri 2 + Rust + TypeScript + React) orientada a descargar series públicas de Manga, Manhwa y Manhua en formato CBZ, ZIP, EPUB, PDF o carpetas de imágenes en cualquier disco local o externo (`C:`, `D:`, `E:`, USB), con lector integrado, reanudación segura, control prioritario de cola e historial SQLite.

## Características principales

- **24 extractores nativos + perfiles JSON personalizados**:
  - Soporte integrado para MANGA Plus (`mangaplus.shueisha.co.jp`), ComicWalker, NicoNico Manga, Kuaikan Manhua, WeebCentral, MangaPill, MangaHere / FanFox, DemonicScans, ManhuaPlus, WEBTOON, Naver Webtoon, Dongman Manhua, Tapas, RawKuma, Dynasty Reader, NamiComi, VortexScans, RizzFables, MangaRead, MangaNato, MangaFreak, TCB Scans, ZinManga y MangaDistrict.
  - Perfiles JSON externos en `profiles/` con selectores CSS, captura XHR opcional y `descramble` de cuadrícula o tiras.
- **Descarga resiliente e íntegra**:
  - Reanudación por rangos HTTP `206` con validación de `Content-Range`, `ETag` y `If-Range`.
  - Limitador de tasa por host, reintentos con `Retry-After` / backoff exponencial, `robots.txt` opcional (con soporte RFC 9309 `*` y `$`) y protección SSRF IPv4/IPv6.
  - Descodificación DRM pública (XOR / `descramble` de tiles) y validación de imágenes antes de empaquetar.
- **Exportación y biblioteca**:
  - Exportación a **CBZ / ZIP** (con `ComicInfo.xml` y agrupación por volúmenes), **EPUB** (diseño fijo RTL/LTR), **PDF** multipágina ISO 32000-1 o carpetas crudas.
  - **Lector integrado** dentro de la app, caché local de portadas con sinopsis, auditoría CRC-32/PDF, deduplicación opcional por SHA-256 + dHash y seguimiento de actualizaciones en historial SQLite.

## Requisitos de ejecución portátil

- Windows 10 / 11 x64 con WebView2 (integrado en Windows 11 y Edge).
- **Node.js 20+** instalado en el sistema (o junto al ejecutable en `node\node.exe`) para ejecutar el worker de extracción.
- Opcional: **Playwright + Chromium** si habilitas el fallback de navegador en sitios dinámicos.

## Desarrollo y compilación

```powershell
cd "<carpeta>\app"
npm install
npm run worker:build
npm test
npm run test:e2e
cargo test --manifest-path src-tauri/Cargo.toml
```

Para generar el ejecutable de distribución:

```cmd
build_release.cmd
```

## Términos, Condiciones y Licencia

- **Licencia**: [MIT License](./LICENSE) — software libre entregado "tal cual" (`AS IS`), sin garantías.
- **Términos y Condiciones de Uso**: consulta [TERMS.md](./TERMS.md). El software está destinado exclusivamente a respaldo/lectura personal sin conexión de contenido públicamente accesible, respetando los derechos de autor, los Términos de Servicio de cada plataforma y `robots.txt`. No elude muros de pago ni CAPTCHAs, y el usuario asume total responsabilidad por su uso.

