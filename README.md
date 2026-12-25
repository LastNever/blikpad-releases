<div align="center">
  <img src="assets/logo.png" width="84" height="84" alt="Blikpad logo" />
  <h1>Blikpad</h1>
  <p><strong>Instant-launch local viewer &amp; lightweight editor for Markdown, code, logs, CSV, Parquet, and Excel on Windows.</strong><br/>Built in Rust and GPU-rendered with GPUI.</p>

  <p>
    <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="Platform: Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/first%20frame-~490%E2%80%93525%20ms-14b8a6" alt="First Frame: ~490-525 ms" />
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
      <p align="center"><sub><strong>Virtualized CSV, Parquet &amp; Multi-Sheet Excel Grid</strong> — Sticky headers, RowGroup/column projection, lazy sheet tabs, and instant scrolling across tens of millions of rows.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Rust source syntax highlighting with docked Find Bar and live match highlights in Tokyo Night theme" />
      <p align="center"><sub><strong>In-Place Editing &amp; Streaming Search (<code>Ctrl+F</code>)</strong> — 36 syntax formats, SIMD-accelerated search, IME support, Undo/Redo, and lossless atomic save.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-settings.png" width="100%" alt="Multi-page searchable Settings Center integrated into Catppuccin Mocha theme" />
      <p align="center"><sub><strong>Searchable Settings Center (<code>Ctrl+,</code>)</strong> — Live theme, font, typography, view, and auto-update configuration backed by clean, sync-ready <code>settings.toml</code>.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-icons.png" width="100%" alt="Distinct multi-resolution Windows Explorer icons for Markdown, CSV, Excel, Parquet, Config, Code, and Text" />
      <p align="center"><sub><strong>Per-Format Explorer Icons</strong> — 8 crisp multi-resolution (<code>256px</code>–<code>16px</code>) icon groups embedded directly in <code>blikpad.exe</code>.</sub></p>
    </td>
  </tr>
</table>

---

## Why Blikpad?

Double-clicking a file should show its contents immediately — whether it is a 4 KB `README.md`, a 30 MB single-line minified JSON payload, a multi-sheet `.xlsx` workbook, an Apache `.parquet` dataset, or a 2 GB production CSV export.

Full IDEs load workspaces, language servers, and extension hosts before showing a single line. Plain system text editors launch quickly, but collapse Markdown into raw punctuation, choke on wide CSVs, cannot open Parquet or Excel workbooks at all, and freeze on multi-megabyte lines.

**Blikpad** treats **cold-to-first-frame latency** and **strictly viewport-bounded work** as hard architectural invariants:

- **No plugin host, no Electron, no webview.** Native Direct3D 11 + DirectWrite rendering via GPUI, with a custom theme-integrated `TitleBar` that blends seamlessly into every light and dark palette.
- **Constant work per frame.** Every frame decodes, highlights, and shapes only the ~40–60 lines or visible table cells on screen.
- **Hybrid file backing.** Text files up to `32 MiB` load into memory for full in-place editing without holding Windows file-sharing locks; larger files use zero-copy read-only `mmap` while a background thread indexes lines at **1.3–1.9 GB/s**.

---

## Key Capabilities

- **Live Markdown Typography + Outline Sidebar (`Alt+V`, `Ctrl+Shift+O`)**
  Renders headings, bold/italic/strikethrough, inline code, links, nested blockquotes, bullet/numbered/task lists, syntax-highlighted fenced code blocks, and pixel-aligned pipe tables. Includes a collapsible **Outline** sidebar (`#`–`######`) with active-section scroll tracking and one-click jumping. While editing in Preview mode, the active caret line automatically reveals raw Markdown markers so formatting edits feel effortless.
- **Virtualized CSV, Parquet &amp; Excel Workbooks (`Alt+V`)**
  - **CSV &amp; TSV (`.csv`, `.tsv`)**: Zero-copy RFC 4180 field splitting over multi-gigabyte memory-mapped files, inferring headers, widths, and numeric right-alignment from the first 64 rows in sub-millisecond time.
  - **Apache Parquet (`.parquet`, `.pq`)**: Built directly on the lightweight `parquet` reader (without heavy `arrow-*` runtime dependencies). Binary-searches RowGroup offsets and projects **only horizontally visible columns** on demand (supporting Snappy, Zstd, LZ4, Brotli, and Gzip).
  - **Excel &amp; Spreadsheets (`.xlsx`, `.xls`, `.xlsm`, `.xlsb`, `.ods`)**: Lazy per-sheet loading with a bottom multi-sheet tab bar — switching worksheets loads and caches only the selected sheet.
- **Streaming In-File Search (`Ctrl+F`)**
  Docked Find Bar with `Enter` / `Shift+Enter` (`F3` / `Shift+F3`) navigation, Case-Sensitive (`Aa`) and Whole-Word toggles, live match counts, and viewport match highlights. Powered by cancellable background SIMD `memmem` scanning across UTF-8, GB18030, 2 GB `mmap` files, and tabular cells.
- **Lightweight In-Place Editing &amp; Atomic Save (`Ctrl+N`, `Ctrl+S`, `Ctrl+Shift+S`)**
  Create scratch buffers (`Ctrl+N`) or edit any in-memory text file (`≤ 32 MiB`) directly with full Windows IME composition, Cut/Copy/Paste, word deletion, Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), dirty indicator (`●`), and unsaved-changes protection. Saving writes to a temporary file and atomically renames it while preserving the file's original **encoding** (`UTF-8`, `UTF-16 LE/BE`, `GB18030`), **BOM**, and **line endings** (`LF` / `CRLF`).
- **Searchable Settings Center (`Ctrl+,`) &amp; 36 Bundled Themes**
  Configure **Appearance &amp; Themes** (36 built-in palettes including *Catppuccin*, *Tokyo Night*, *Everforest*, *Flexoki*, *Gruvbox*, *Solarized*, *Ayu*, *Molokai*, plus custom `.json` themes), **Editor &amp; View** (DirectWrite-validated UI/Prose/Code fonts, font sizes, line height, tab width, wrap &amp; outline defaults), **Files &amp; Sync**, and **Auto-Updates** — all applied live without restarting.
- **Distinct Per-Format Explorer Icons &amp; Zero-Startup-Cost Auto-Updates**
  Embeds 8 multi-size icon groups directly inside `blikpad.exe` so Markdown, CSV, Excel, Parquet, Config, Code, and Text files each display a recognizable icon in Windows Explorer. Background update checks load `winhttp.dll` dynamically via `LoadLibraryExW` seconds after the first frame is on screen and verify `SHA-256` checksums before upgrading.

---

## Installation

Download and run **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)** (Windows 10 / 11 64-bit).

What the installer sets up:

- **Per-user install by default** (`%LOCALAPPDATA%\Programs\Blikpad`) — no administrator UAC prompt required, enabling seamless background auto-updates. (An *Install for all users* option is also available.)
- **Explorer context menu** — adds **Open with Blikpad** when right-clicking files, folders, or folder backgrounds.
- **Per-format Explorer icons &amp; "Open with" registration** — registers category ProgIds (`Blikpad.Markdown`, `Blikpad.Csv`, `Blikpad.Spreadsheet`, `Blikpad.Parquet`, `Blikpad.Config`, `Blikpad.Code`, `Blikpad.Text`) with distinct icons, and optionally associates text/data formats without hijacking Office `.xlsx`/`.xls` defaults unless chosen.
- **Command-line access** — adds `blikpad` to your `PATH`:

```powershell
blikpad .\notes.md
blikpad .\datasets\telemetry.parquet
blikpad .\reports\metrics.xlsx
```

---

## Configuration &amp; Cross-Device Sync

Blikpad separates **program binaries &amp; update caches** from **user configuration**, making it effortless to sync your preferences and themes across machines using Git, Syncthing, OneDrive, Dropbox, or dotfile managers:

| Path | Contents | Sync Across Devices? |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | Theme, language, fonts, typography, view defaults, and update toggle | **Yes** — plain TOML; comments and formatting are preserved |
| `%APPDATA%\Blikpad\themes\` | Custom `.json` theme files (override built-in themes of the same name) | **Yes** — lightweight JSON files |
| `%APPDATA%\Blikpad\state.json` | Last window monitor/bounds and cached active theme | Optional (machine-specific convenience state) |
| `%LOCALAPPDATA%\Programs\Blikpad\` | Installed `blikpad.exe` and uninstaller | **No** — managed by installer &amp; auto-updater |
| `%LOCALAPPDATA%\Blikpad\updates\` | Temporary staged installer during updates | **No** — local cache, cleaned automatically |

Upgrading or uninstalling Blikpad **never overwrites or deletes** `%APPDATA%\Blikpad`.

### `settings.toml` Reference

All fields in `%APPDATA%\Blikpad\settings.toml` are optional and editable either via **Settings (`Ctrl+,`)** or by hand:

```toml
theme = "Catppuccin Mocha"   # Omit to follow Windows Light / Dark appearance
language = "en"              # "en" or "zh-CN"; omit to follow system locale

[font]
ui = "Segoe UI"                      # Interface font
prose = "Segoe UI"                   # Markdown and plain-text font
code = "Cascadia Mono"               # Code, JSON, log, and table font (default: Consolas)
fallbacks = ["Microsoft YaHei UI"]   # Ordered CJK / symbol fallback fonts

[editor]
prose_font_size = 15
code_font_size = 13
line_height = 1.6     # Multiplier relative to font size (1.0 – 3.0)
tab_size = 4          # Tab width in spaces (1 – 16)
line_numbers = true   # Show line numbers for code and data formats

[view]
soft_wrap_prose = true    # Default soft word wrap for Markdown and plain text
soft_wrap_code = false    # Default soft word wrap for code, config, and logs
outline_default = true    # Open the Outline sidebar automatically for Markdown files
default_rendered = true   # Open Markdown in Preview and CSV/TSV in Table view by default

[update]
enabled = true        # Download verified updates in the background (set false to disable)
```

---

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New untitled document / Open file | `Ctrl+N`, `Ctrl+O` |
| Save / Save As | `Ctrl+S`, `Ctrl+Shift+S` |
| Find in file / Next / Previous match | `Ctrl+F`, `F3` (`Enter`), `Shift+F3` (`Shift+Enter`) |
| Go to line or row | `Ctrl+G` (or click `Ln / Col` in the status bar) |
| Toggle Markdown Outline sidebar | `Ctrl+Shift+O` |
| Open Settings Center | `Ctrl+,` |
| Toggle Rendered Preview / Table vs. Source | `Alt+V` |
| Toggle soft word wrap | `Alt+Z` |
| Undo / Redo | `Ctrl+Z`, `Ctrl+Y` (`Ctrl+Shift+Z`) |
| Cut / Copy / Paste / Select all | `Ctrl+X`, `Ctrl+C`, `Ctrl+V`, `Ctrl+A` |
| Move caret / navigate table cells | `←` `→` `↑` `↓`, `Home`, `End`, `PageUp`, `PageDown` |
| Move or delete by word | `Ctrl+←`, `Ctrl+→`, `Ctrl+Backspace`, `Ctrl+Delete` |
| Jump to start / end of file | `Ctrl+Home`, `Ctrl+End` |
| Scroll viewport without moving caret | `Ctrl+↑`, `Ctrl+↓`, `Alt+PageUp`, `Alt+PageDown` |
| Horizontal scroll | `Shift` + Mouse Wheel (or touchpad horizontal swipe) |

---

## Performance

Measured on Windows 11 Pro (Intel Xeon W-2255, NVIDIA Quadro P400, release build with Thin LTO). Process creation to first presented frame (`-NoActivate`), median of 10 runs:

| Workload | File Size | Open &amp; Sniff | First Frame Presented | Layout &amp; Paint Slice |
| --- | ---: | ---: | ---: | ---: |
| Empty window | — | — | **419–527 ms** | 16 ms |
| `sample.md` (Markdown Preview + Outline) | 28 KB | 0.4 ms | **521 ms** | 49 ms |
| `prose.md` (72 KB Long-Paragraph Markdown) | 72 KB | 0.6 ms | **512 ms** | 35 ms |
| `gbk.csv` (GBK CSV Table) | 72 KB | 0.7 ms | **492 ms** | 15 ms |
| `metrics.xlsx` (3-Sheet Excel Workbook) | 122 KB | 12.6 ms | **489 ms** | 17 ms |
| `telemetry.parquet` (500K rows, Snappy Parquet) | 9.6 MB | 10.3 ms | **496 ms** | 20 ms |
| `minified.json` (Single-line JSON) | 30 MB | 16.0 ms | **493 ms** | 22 ms |
| `big.csv` (32.4M rows, mmap CSV Table) | **2.0 GB** | **6.0 ms** | **526 ms** | 21 ms |

- **Why file size and columnar formats barely change startup:** Files open on a parallel worker thread while Direct3D and DirectWrite initialize; Parquet only samples 64 rows from RowGroup 0 and projects visible columns on demand, while Excel lazily parses only the active sheet.
- **Why network code never slows launch:** `winhttp.dll` is loaded dynamically via `LoadLibraryExW` seconds after the first frame is already on screen, keeping network libraries completely out of the executable's static PE import table.

---

## Project Status &amp; Roadmap

Blikpad `v0.1.6` combines sub-second multi-format viewing and lightweight editing — Markdown with native Mermaid serpentine/multi-row flowcharts, stateDiagram, ER &amp; sequence diagrams with multiline edge labels, 2D LaTeX math, clickable task checkboxes, adaptive multi-line tables, clickable links, inline PNG/SVG images &amp; PDF export; 36 syntax formats with `Ctrl+Wheel` zoom; CSV/TSV, Parquet, and multi-sheet Excel with native typography, sort, filter &amp; draggable column resize; editable Word `.docx` with high-fidelity merged tables, clickable form checkboxes &amp; style-preserving save; native PowerPoint (`.pptx`/`.ppt`) viewer with presentation mode; continuous-scroll native Windows PDF with bookmarks &amp; highlighted text search; an integrated **Image Editor** (crop, rotate/flip, brush, highlighter, line, arrow, shapes, mosaic, IME text annotations, undo/redo, clipboard copy &amp; atomic save); and in-memory Archives (`zip`/`rar`/`tar`/`tar.gz`/`gz`/`7z`) — wrapped in a multi-tab workspace with Windows 11 Explorer context menu integration, cross-process same-file focus deduplication, real-time cross-window settings sync, configurable UI font sizing, persistent left activity rail, unified folder/outline sidebar, streaming search, and a full Settings Center. Planned next milestones:

- **Piece-Table Editing for Multi-GB Files** — incremental edits over memory-mapped files without rewriting gigabyte buffers.
- **Search &amp; Replace + Regular Expressions** — regex mode and batch replace on top of the streaming search engine.
- **Optional Single-Instance Quick-Launch** — reuse a warm GPU device for sub-50 ms window opens.
- **WebDAV Sync** — first-class sync for notes and `settings.toml` across self-hosted NAS devices.
