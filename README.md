<div align="center">
  <img src="assets/logo.png" width="84" height="84" alt="Blikpad logo" />
  <h1>Blikpad</h1>
  <p><strong>Double-click any file, open in half a second.</strong><br/>A native Windows universal file viewer &amp; lightweight editor for <strong>Word, PowerPoint, PDF, Excel, CSV, Parquet, Markdown, code, logs, images (with built-in editor), and archives</strong> — built in Rust and GPU-rendered with GPUI.</p>

  <p>
    <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="Platform: Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/first%20frame-~475%E2%80%93495%20ms-14b8a6" alt="First Frame: ~475-495 ms" />
    <img src="https://img.shields.io/badge/engine-Rust%20%2B%20GPUI-334155" alt="Built with Rust & GPUI" />
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe"><strong>⬇ Download Installer (Windows x64)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/LastNever/blikpad-releases/releases">All Releases &amp; Checksums</a>
  </p>
</div>

<br/>

<p align="center">
  <img src="docs/images/preview-markdown.png" width="100%" alt="Blikpad rendering Markdown with seamless dark TitleBar, collapsible Outline sidebar, syntax-highlighted code blocks, and task lists" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-csv.png" width="100%" alt="Virtualized multi-sheet Excel and CSV/Parquet table view in Flexoki Light theme" />
      <p align="center"><sub><strong>Virtualized CSV, Parquet &amp; Multi-Sheet Excel Grid</strong> — Native Excel styles, sticky headers, sort &amp; filter, column resize, and instant scrolling across tens of millions of rows.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Rust source syntax highlighting with docked Find Bar and live match highlights in Tokyo Night theme" />
      <p align="center"><sub><strong>In-Place Editing &amp; Streaming Search (<code>Ctrl+F</code>)</strong> — 36 syntax formats, SIMD-accelerated search, IME support, Undo/Redo, and lossless atomic save.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-settings.png" width="100%" alt="Multi-page searchable Settings Center integrated into Catppuccin Mocha theme" />
      <p align="center"><sub><strong>Searchable Settings Center (<code>Ctrl+,</code>)</strong> — Live theme, font, UI scaling, file associations, and auto-update settings synced across open windows via <code>settings.toml</code>.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-icons.png" width="100%" alt="Distinct multi-resolution Windows Explorer icons embedded directly in blikpad.exe" />
      <p align="center"><sub><strong>Per-Format Explorer Icons &amp; Win11 Context Menu</strong> — 13 multi-resolution (<code>256px</code>–<code>16px</code>) icon groups embedded directly in <code>blikpad.exe</code>, plus native Windows 11 top-level context menu support.</sub></p>
    </td>
  </tr>
</table>

---

## Supported Formats at a Glance

| Category | Extensions | Highlights |
| --- | --- | --- |
| **Office &amp; PDF** | `.docx`, `.pptx`, `.ppt`, `.ppsx`, `.potx`, `.pdf` | Editable Word (merged tables, clickable form checkboxes, style-preserving save); native PowerPoint viewer + `F5` presentation mode; continuous Windows native PDF with bookmarks &amp; highlighted text search |
| **Spreadsheets &amp; Data** | `.xlsx`, `.xls`, `.xlsm`, `.xlsb`, `.ods`, `.csv`, `.tsv`, `.parquet`, `.pq` | Multi-sheet Excel with native typography/merges/borders; zero-copy multi-GB CSV/TSV; lightweight Parquet with RowGroup search &amp; visible-column projection; sort, filter &amp; draggable column resize |
| **Markdown &amp; Docs** | `.md`, `.markdown`, `.txt`, `.log` | Live preview + collapsible outline, native Mermaid diagrams (flowcharts, state, ER, sequence), 2D LaTeX math, clickable task checkboxes, inline PNG/SVG &amp; PDF export (`Ctrl+Shift+E`) |
| **Code &amp; Config** | 36 formats (`.rs`, `.py`, `.ts`, `.js`, `.go`, `.c`/`.cpp`, `.java`, `.json`, `.jsonl`, `.toml`, `.yaml`, `.xml`, `.sql`, `.sh`, `.ps1`, `Dockerfile`, …) | Viewport syntax highlighting, `Ctrl+Wheel` zoom, `≤ 32 MiB` full IME in-place editing &amp; atomic save, zero-copy `mmap` for multi-GB logs &amp; 30 MB single-line JSON |
| **Images (View + Edit)** | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.ico`, `.svg` | Instant viewing plus built-in non-destructive **Image Editor**: crop, rotate/flip, brush, highlighter, line, arrow, shapes, mosaic, IME text annotations, undo/redo, clipboard copy &amp; atomic save |
| **Archives** | `.zip`, `.rar` (RAR4/RAR5), `.7z`, `.tar`, `.tar.gz`, `.tgz`, `.gz` | Open without extracting: collapsible folder tree, instant in-memory preview of nested files (text, images, Office, PDF, PPTX), and safe single-file or full extraction |
| **Unknown Binaries** | `.bin`, `.dat`, `.rom`, `.hex`, `.wasm`, `.exe`, `.dll`, `.sqlite`, any unknown binary | Zero-copy Hex + ASCII inspector with 20+ magic header signatures (read-only fallback; toggleable or overridable via external plugins) |

---

## Why Blikpad?

Double-clicking a file should show its contents immediately — whether it is a Word contract, a 20-slide PowerPoint deck, a PDF manual, a screenshot to annotate, a `.rar` archive, a multi-sheet `.xlsx` workbook, an Apache `.parquet` dataset, a 30 MB minified JSON payload, or a 2 GB production CSV export.

Full Office suites and IDEs spend seconds loading splash screens, workspaces, language servers, and extension hosts before showing a single page. Built-in system viewers scatter you across half a dozen inconsistent apps and choke on wide CSVs, Parquet files, or multi-megabyte lines.

**Blikpad** treats **cold-to-first-frame latency** and **strictly viewport-bounded work** as hard architectural invariants:

- **No Electron, no WebView, no heavy Node extension host.** Native Direct3D 11 + DirectWrite rendering via GPUI, with a custom theme-integrated `TitleBar` and a zero-cold-start dual-layer native plugin architecture (`blikpad-plugin-api` + modular built-in crates + lazy on-demand `blikpad-plugin-host` external native subprocesses over stdio RPC + Windows Shared Memory).
- **Constant work per frame.** Every frame decodes, highlights, and shapes only the visible lines, table cells, PDF pages, or slides on screen.
- **Hybrid file backing.** Text files up to `32 MiB` load into memory for full in-place editing without holding Windows file-sharing locks; larger files use zero-copy read-only `mmap` while a background thread indexes lines at **1.3–1.9 GB/s**.

---

## Key Capabilities

- **Office Documents &amp; Native PDF (`.docx`, `.pptx`/`.ppt`, `.pdf`)**
  - **Word (`.docx`)**: Native OOXML rich layout preserving fonts, sizes, colors, lists, high-fidelity horizontally/vertically merged tables (`gridSpan`/`vMerge`), explicit borders/shading, clickable form checkboxes, in-place editing with style-preserving save, outline navigation, and PDF export.
  - **PowerPoint (`.pptx`, `.ppt`, `.ppsx`, `.potx`)**: Lazy per-slide rendering with three modes (Single Slide with thumbnail rail + speaker notes, Continuous virtualized scroll, Slide Sorter grid), full-deck text search, and `F5` / `Shift+F5` immersive presentation mode (`B` black / `W` white / `N` speaker notes).
  - **PDF (`.pdf`)**: Continuous multi-page virtualized rendering powered by Windows native `Windows.Data.Pdf` (zero bundled PDF DLLs, zero cold-start penalty), with bookmark outline sidebar and embedded text-layer search with coordinate highlights.
- **Markdown, 36 Code Formats &amp; Lightweight Editing (`Alt+V`, `Ctrl+S`, `Ctrl+Shift+E`)**
  - **Live Markdown**: Headings, inline styling, clickable links, clickable task checkboxes, adaptive multi-line tables, inline PNG/SVG images, native **Mermaid** diagrams (flowcharts with serpentine auto-wrap &amp; multiline edge labels, `stateDiagram`, ER &amp; sequence diagrams), **2D LaTeX math**, collapsible Outline sidebar (`Ctrl+Shift+O`), and one-click PDF export (`Ctrl+Shift+E`). While editing in Preview mode, the active caret line reveals raw Markdown markers automatically.
  - **In-Place Editing &amp; Atomic Save**: Create scratch buffers (`Ctrl+N`) or edit any `≤ 32 MiB` text file with full Windows IME composition, Cut/Copy/Paste, word deletion, Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), dirty indicator (`●`), and atomic temp-file-then-rename saving that preserves original **encoding** (`UTF-8`, `UTF-16 LE/BE`, `GB18030`), **BOM**, and **line endings** (`LF` / `CRLF`).
- **Virtualized CSV, Parquet &amp; Multi-Sheet Excel (`Alt+V`)**
  - **CSV &amp; TSV**: Zero-copy RFC 4180 field splitting over multi-gigabyte `mmap` files, inferring headers, widths, and numeric alignment from the first 64 rows in sub-millisecond time.
  - **Apache Parquet**: Built directly on the lightweight `parquet` crate (no heavy `arrow-*` runtime). Binary-searches RowGroup offsets and projects **only horizontally visible columns** on demand (Snappy, Zstd, LZ4, Brotli, Gzip).
  - **Excel &amp; Spreadsheets**: Lazy per-sheet loading with bottom worksheet tabs, restoring native Excel fonts, font sizes/colors, borders, merged cells, text wrapping, and row heights — plus searchable column selector, **SQL `WHERE` multi-condition filtering**, clickable header `↑↓` sort arrows &amp; filter popovers, cell right-click quick filter, draggable column resize, and `Ctrl+Wheel` zoom.
- **Image Viewer &amp; Built-In Image Editor**
  - Fast hardware-accelerated viewing for `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.bmp`, `.ico`, and `.svg`, plus a non-destructive **Image Editor**: crop, 90° rotate/flip, brush, highlighter, line, arrow, rectangle/ellipse, mosaic, anti-aliased IME text annotations, 64-step Undo/Redo, clipboard copy, and atomic save.
- **Zero-Extract Archive Explorer**
  - Inspect `.zip`, `.rar` (RAR4/RAR5), `.7z`, `.tar`, `.tar.gz`/`.tgz`, and `.gz` packages immediately without unpacking to disk: collapsible directory tree, in-memory preview of nested files (up to `64 MiB`, including nested Markdown, code, images, Word, PDF, and PowerPoint), plus safe single-file or full extraction.
- **Multi-Tab Workspace, Search &amp; Windows Integration**
  - Multi-tab workspace with persistent left activity rail and unified Folder / Outline / Archive sidebar (`Ctrl+B`), cross-process same-file focus deduplication, real-time cross-window settings sync, docked SIMD streaming search (`Ctrl+F`), **36 built-in themes** + searchable Settings Center (`Ctrl+,`, including configurable UI font size and per-group file associations), **Windows 11 top-level Explorer context menu** (`blikpad_shell_ext.dll`), **13 embedded multi-size icon groups**, and zero-startup-cost background auto-updates (`LoadLibraryExW("winhttp.dll")` + `SHA-256` verification).

---

## Installation

Download and run **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)** (Windows 10 / 11 64-bit).

What the installer sets up:

- **Per-user install by default** (`%LOCALAPPDATA%\Programs\Blikpad`) — no administrator UAC prompt required, enabling seamless background auto-updates. (An *Install for all users* option is also available.)
- **Windows 11 top-level &amp; classic Explorer context menu** — adds **Open with Blikpad** right in the Windows 11 top-level menu (via sparse MSIX `blikpad_shell_ext.dll`) as well as classic menus for files, folders, and folder backgrounds.
- **13 embedded icon groups &amp; optional file associations** — registers 12 category ProgIds (`Markdown`, `Csv`, `Spreadsheet`, `Parquet`, `Config`, `Code`, `Text`, `Word`, `Pdf`, `Image`, `Archive`, `Presentation`) with crisp multi-resolution icons. Text/data/code formats can associate out of the box, while Office, PDF, Image, and Archive defaults stay untouched unless you opt in during setup or in **Settings → Files &amp; Sync**.
- **Command-line access** — adds `blikpad` to your `PATH`:

```powershell
blikpad .\notes.md
blikpad .\proposal.docx
blikpad .\deck.pptx
blikpad .\datasets\telemetry.parquet
blikpad .\project-folder
```

---

## Configuration &amp; Cross-Device Sync

Blikpad separates **program binaries &amp; update caches** from **user configuration**, making it effortless to sync your preferences and themes across machines using Git, Syncthing, OneDrive, Dropbox, or dotfile managers:

| Path | Contents | Sync Across Devices? |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | Theme, language, fonts, UI &amp; editor sizing, view defaults, and update toggle | **Yes** — plain TOML; comments and formatting are preserved |
| `%APPDATA%\Blikpad\themes\` | Custom `.json` theme files (override built-in themes of the same name) | **Yes** — lightweight JSON files |
| `%APPDATA%\Blikpad\state.json` | Last window monitor/bounds and cached active theme | Optional (machine-specific convenience state) |
| `%LOCALAPPDATA%\Programs\Blikpad\` | Installed `blikpad.exe`, shell extension DLL, and uninstaller | **No** — managed by installer &amp; auto-updater |
| `%LOCALAPPDATA%\Blikpad\plugins\` | Installed external `.bpk` native plugins &amp; `plugins-index.json` cache | **No** — platform-specific binaries, indexed with 0 ms cold-start scan |
| `%LOCALAPPDATA%\Blikpad\updates\` | Temporary staged installer during updates | **No** — local cache, cleaned automatically |

Upgrading or uninstalling Blikpad **never overwrites or deletes** `%APPDATA%\Blikpad`.

### `settings.toml` Reference

All fields in `%APPDATA%\Blikpad\settings.toml` are optional and editable either via **Settings (`Ctrl+,`)** or by hand:

```toml
theme = "Catppuccin Mocha"   # Omit to follow Windows Light / Dark appearance
language = "en"              # "en" or "zh-CN"; omit to follow system locale

[font]
ui = "Segoe UI"                      # Interface font
ui_size = 16                         # Base UI font size in px (10 – 28)
prose = "Segoe UI"                   # Markdown, Word, and plain-text font
code = "Cascadia Mono"               # Code, JSON, log, and table font (default: Consolas)
fallbacks = ["Microsoft YaHei UI"]   # Ordered CJK / symbol fallback fonts

[editor]
prose_font_size = 15
code_font_size = 13
line_height = 1.6     # Multiplier relative to font size (1.0 – 3.0)
tab_size = 4          # Tab width in spaces (1 – 16)
line_numbers = true   # Show line numbers for code and data formats

[view]
default_rendered_mode = true   # Open Markdown in Preview and CSV/TSV in Table view by default
markdown_outline = true        # Open the Outline sidebar automatically for Markdown files
soft_wrap_code = false         # Default soft word wrap for code, config, and logs

[update]
enabled = true        # Download verified updates in the background (set false to disable)

[sync]
# remote_uri = "file:///D:/OneDrive/BlikpadSync" # Or "webdavs://dav.example.com/blikpad" (conflict-safe bidirectional settings/themes sync)

[plugins]
auto_resolve_conflicts = true   # Auto-hand over overlapping extensions (e.g. custom .xlsx) without disabling unrelated formats
auto_disable_shadowed = true    # Auto-pause non-core plugins when 100% of their extensions are covered; auto-restore on disable
disabled = []                   # Optional list of disabled plugin IDs (e.g. ["builtin.format.pdf"])
# marketplace_url = "https://lastnever.github.io/blikpad-registry/index.json" # Custom static plugin registry JSON
# [plugins.extension_overrides] # Explicit per-extension ownership overrides (e.g. xlsx = "community.my-xlsx")
# [plugins.scheme_overrides]    # Explicit per-storage-scheme overrides (e.g. webdav = "official.storage.webdav")
```

---

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New untitled document / Open file / Open folder | `Ctrl+N`, `Ctrl+O`, `Ctrl+Alt+O` |
| Close current tab | `Ctrl+W` |
| Save / Save As / Export PDF | `Ctrl+S`, `Ctrl+Shift+S`, `Ctrl+Shift+E` |
| Find in file / Next / Previous match | `Ctrl+F`, `F3` (`Enter`), `Shift+F3` (`Shift+Enter`) |
| Go to line or row | `Ctrl+G` (or click `Ln / Col` in the status bar) |
| Toggle left sidebar / Toggle Outline | `Ctrl+B`, `Ctrl+Shift+O` |
| Open Settings Center | `Ctrl+,` |
| Toggle Rendered Preview / Table vs. Source | `Alt+V` |
| Toggle soft word wrap | `Alt+Z` |
| Zoom in / out / reset (text, table, PDF, image, PPT) | `Ctrl+Wheel`, `Ctrl+=`, `Ctrl+-`, `Ctrl+0` |
| PowerPoint presentation (from start / current slide) | `F5`, `Shift+F5` (`B` black, `W` white, `N` notes, `Esc` exit) |
| Undo / Redo | `Ctrl+Z`, `Ctrl+Y` (`Ctrl+Shift+Z`) |
| Cut / Copy / Paste / Select all | `Ctrl+X`, `Ctrl+C`, `Ctrl+V`, `Ctrl+A` |
| Move caret / navigate table cells | `←` `→` `↑` `↓`, `Home`, `End`, `PageUp`, `PageDown` |
| Move or delete by word | `Ctrl+←`, `Ctrl+→`, `Ctrl+Backspace`, `Ctrl+Delete` |
| Jump to start / end of file | `Ctrl+Home`, `Ctrl+End` |
| Scroll viewport without moving caret | `Ctrl+↑`, `Ctrl+↓`, `Alt+PageUp`, `Alt+PageDown` |
| Horizontal scroll | `Shift` + Mouse Wheel (or touchpad horizontal swipe) |

---

## Performance

Measured on Windows 11 Pro (Intel Xeon W-2255, NVIDIA Quadro P400, release build with Thin LTO, `-NoActivate`). Warm startup medians from OS process creation to first presented frame:

| Workload | File Size | First Frame Presented (Min) | Layout &amp; Paint Slice |
| --- | ---: | ---: | ---: |
| `sample.md` (Markdown Preview + Table + Outline, v0.1.6) | 28 KB | **474 ms** (416 ms) | 25 ms |
| `big.csv` (32.4M rows, mmap CSV Table, v0.1.6) | **2.0 GB** | **494 ms** (451 ms) | 22 ms |
| `metrics.xlsx` (3-Sheet Excel + Native Styles) | 122 KB | **520 ms** (417 ms) | 24 ms |
| `telemetry.parquet` (500K rows, Snappy Parquet) | 9.6 MB | **496 ms** | 20 ms |
| `minified.json` (Single-line JSON) | 30 MB | **493 ms** | 22 ms |
| Real-world `.docx` (Merged Tables + Multi-Font Form) | 15.5 KB | **518 ms** (504 ms) | 19 ms |
| `demo_20slides.pptx` (20-Slide PPTX + Thumbnail Rail) | 18.1 KB | **629 ms** (549 ms) | 27 ms |
| `demo_bundle.rar` (RAR5 Archive + Collapsible Tree) | 18.2 KB | **649 ms** (559 ms) | 22 ms |

- **Why file size and rich formats barely affect launch:** Files open on a parallel worker thread while Direct3D and DirectWrite initialize. Parquet samples 64 rows and projects only visible columns; Excel lazily parses the active sheet; PPTX and PDF lazily decode only visible pages/slides.
- **Why network code never slows launch:** `winhttp.dll` is kept completely out of the executable's static PE import table and loaded dynamically via `LoadLibraryExW` seconds after the first frame is already on screen.

---

## Roadmap &amp; Format Priorities

Blikpad `v0.1.7` already covers daily documents, spreadsheets, code, images, and archives in a single sub-second native app. Next up:

### Next Format Priorities
- **P0 · System-Decoded Video &amp; Audio** — lightweight playback using built-in Windows Media Foundation decoders (zero bundled FFmpeg bloat, zero cold-start impact).

### Core Workflow Milestones
- **Dual-Layer Native Plugin, Cloud &amp; Sync Foundation (Ready in v0.1.7)** — Built-in zero-copy Hex/Magic binary fallback (`builtin.format.hex`), conflict-safe bidirectional settings/themes sync (`builtin.sync.bidirectional`), lazy on-demand external native subprocess runtime (`blikpad-plugin-host`, JSON RPC v1 + Windows SHM > 256 KiB), `blikpad-ext-sdk`, official external `.bpk` plugins (`blikpad-ext-hex`, `blikpad-ext-webdav` for `webdav://` &amp; `webdavs://`), `.bpk` packer &amp; static `registry/index.json` validator, and `--dev-plugin <dir>` hot debugging are all implemented. Next up: publish standalone `LastNever/blikpad-sdk` &amp; `LastNever/blikpad-registry` repos plus ZSpace NAS / S3 / SFTP plugins.
- **Piece-Table Editing for Multi-GB Files** — incremental edits over memory-mapped files without rewriting gigabyte buffers.
- **Search &amp; Replace + Regular Expressions (`Ctrl+H`)** — regex mode and batch replace on top of the streaming SIMD search engine.
- **Optional Warm Single-Instance Launch** — reuse a warm GPU device for sub-50 ms window opens.

### Explicit Non-Goals (Keeping Blikpad Fast)
- **No heavy WebView / Node IDE plugin host or language servers (LSP).**
- **No heavy CAD / proprietary engineering formats (e.g. `DWG`) bundled into core.**
- **No bundled software codecs for patent-encumbered formats (e.g. `HEVC`) or heavy `arrow-*` runtimes.**
