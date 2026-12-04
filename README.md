<div align="center">
  <img src="assets/logo.svg" width="84" height="84" alt="Blikpad logo" />
  <h1>Blikpad</h1>
  <p><strong>Instant-launch local viewer for Markdown, code, logs, and multi-gigabyte CSVs on Windows.</strong><br/>Built in Rust and GPU-rendered with GPUI.</p>

  <p>
    <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="Platform: Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/first%20frame-~500%20ms-14b8a6" alt="First Frame: ~500 ms" />
    <img src="https://img.shields.io/badge/engine-Rust%20%2B%20GPUI-334155" alt="Built with Rust & GPUI" />
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe"><strong>⬇ Download Installer (Windows x64)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/LastNever/blikpad-releases/releases">All Releases & Checksums</a>
  </p>
</div>

<br/>

<p align="center">
  <img src="docs/images/preview-markdown.png" width="100%" alt="Blikpad rendering Markdown with live typography, syntax-highlighted code blocks, task lists, and tables" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-csv.png" width="100%" alt="Virtualized CSV table view in Flexoki Light theme" />
      <p align="center"><sub><strong>Virtualized CSV / TSV Grid</strong> — Sticky headers, auto-sampled column widths, right-aligned numbers, and instant scrolling across tens of millions of rows.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Rust source syntax highlighting in Tokyo Night theme" />
      <p align="center"><sub><strong>Viewport Syntax Highlighting</strong> — 33 formats and 36 built-in themes with zero startup overhead.</sub></p>
    </td>
  </tr>
</table>

---

## Why Blikpad?

Double-clicking a file should show its contents immediately — whether it is a 4 KB `README.md`, a 30 MB single-line minified JSON payload, or a 2 GB production CSV export.

Full IDEs load workspaces, language servers, and extension hosts before showing a single line. Plain system text viewers launch quickly, but collapse Markdown into raw punctuation, turn wide CSV files into unreadable walls of commas, and freeze on multi-megabyte lines.

**Blikpad** treats **cold-to-first-frame latency** and **strictly viewport-bounded work** as hard architectural invariants:

- **No plugin host, no Electron, no webview.** Native Direct3D 11 + DirectWrite rendering via GPUI.
- **Constant work per frame.** Every frame decodes, highlights, and shapes only the ~40–60 lines currently visible on screen.
- **Non-blocking streaming index.** Small files (`≤ 32 MiB`) read into memory so external tools can overwrite them freely without Windows file locks; larger files use read-only memory mapping while a background thread indexes lines at **1.3–1.9 GB/s**.

---

## Key Capabilities

- **Live Markdown Typography (`Alt+V`)**
  Renders headings, bold/italic/strikethrough, inline code, links, nested blockquotes, bullet/numbered/task lists, syntax-highlighted fenced code blocks, and pixel-aligned pipe tables by default. Switch between **Preview** and **Source** instantly — text selection and `Ctrl+C` always copy the exact underlying Markdown source.
- **Virtualized CSV & TSV Table View (`Alt+V`)**
  Opens `.csv` and `.tsv` files in a clean data grid with a pinned header row and row-number gutter. Column widths and numeric right-alignment are inferred from the first 64 rows in under a millisecond — no full-file scan required. Navigate cells with arrow keys, copy active cells with `Ctrl+C`, jump to any row with `Ctrl+G`, or toggle back to raw source at any time.
- **33 Syntax-Highlighted Languages & Formats**
  Single-pass viewport lexer for Rust, Python, TypeScript, JavaScript, Go, C/C++, C#, Java, Kotlin, Swift, Ruby, PHP, Lua, SQL, Shell, PowerShell, JSON, TOML, YAML, XML, HTML, CSS, INI, and structured logs. Ultra-long split lines automatically fall back to plain text so minified JSON stays effortless.
- **Long-Line & Encoding Resilience**
  Lines exceeding 4,096 bytes are cleanly segmented at character boundaries without mutating file offsets. Supports **UTF-8** (with or without BOM), **UTF-16 LE/BE**, and **GB18030 / GBK** (including automatic per-line GB18030 fallback when Chinese characters appear thousands of lines after an ASCII header).
- **36 Bundled Themes + Custom Theme Sync**
  Ships with 36 curated light and dark themes (*Catppuccin*, *Tokyo Night*, *Everforest*, *Flexoki*, *Gruvbox*, *Solarized*, *Ayu*, *Molokai*, and more). Automatically follows Windows system appearance by default, or lets you pin any theme from the top toolbar.
- **Zero-Startup-Cost Auto-Updates**
  Checks for new releases in the background **after** the window is interactive, downloads the official installer, and verifies its `SHA-256` digest and PE header. Click **Update vX.Y.Z** in the toolbar to upgrade and reopen your current file in one step, or simply close Blikpad to let it update silently on exit.

---

## Installation

Download and run **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)** (Windows 10 / 11 64-bit).

What the installer sets up:

- **Per-user install by default** (`%LOCALAPPDATA%\Programs\Blikpad`) — no administrator UAC prompt required, enabling seamless background auto-updates. (An *Install for all users* option is also available.)
- **Explorer context menu** — adds **Open with Blikpad** when right-clicking any file.
- **Windows "Open with" registration** — registers Blikpad as a candidate viewer for Markdown, CSV/TSV, JSON/TOML/YAML, logs, and source code without hijacking your existing default apps.
- **Command-line access** — adds `blikpad` to your `PATH` so you can open any file from PowerShell or Windows Terminal:

```powershell
blikpad .\notes.md
blikpad .\exports\events-2026.csv
```

---

## Configuration & Cross-Device Sync

Blikpad deliberately separates **program binaries & update caches** from **user configuration**, making it trivial to sync your preferences and themes across machines using Git, Syncthing, OneDrive, Dropbox, or dotfile managers:

| Path | Contents | Sync Across Devices? |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | Fonts, font sizes, theme choice, language, and editor options | **Yes** — plain TOML; comments and formatting are preserved |
| `%APPDATA%\Blikpad\themes\` | Custom `.json` theme files (override built-in themes of the same name) | **Yes** — lightweight JSON files |
| `%APPDATA%\Blikpad\state.json` | Last window monitor/bounds and cached active theme | Optional (machine-specific convenience state) |
| `%LOCALAPPDATA%\Programs\Blikpad\` | Installed `blikpad.exe` and uninstaller | **No** — managed by installer & auto-updater |
| `%LOCALAPPDATA%\Blikpad\updates\` | Temporary staged installer during updates | **No** — local cache, cleaned automatically |

Upgrading or uninstalling Blikpad **never overwrites or deletes** `%APPDATA%\Blikpad`.

### `settings.toml` Reference

All fields in `%APPDATA%\Blikpad\settings.toml` are optional:

```toml
theme = "Catppuccin Mocha"   # Omit to follow Windows Light / Dark appearance
language = "en"              # "en" or "zh-CN"; omit to follow system locale

[font]
ui = "Segoe UI"                      # Interface font
prose = "Segoe UI"                   # Markdown and plain-text font
code = "Cascadia Mono"               # Code, JSON, log, and CSV font (default: Consolas)
fallbacks = ["Microsoft YaHei UI"]   # Ordered CJK / symbol fallback fonts

[editor]
prose_font_size = 15
code_font_size = 13
line_height = 1.6     # Multiplier relative to font size (1.0 – 3.0)
tab_size = 4          # Tab width in spaces (1 – 16)
line_numbers = true   # Show line numbers for code and data formats

[update]
enabled = true        # Download verified updates in the background (set false to disable)
```

---

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Open file | `Ctrl+O` |
| Go to line | `Ctrl+G` (or click `Ln / Col` in the status bar) |
| Toggle Rendered Preview / Table vs. Source | `Alt+V` |
| Toggle soft word wrap | `Alt+Z` |
| Move caret / navigate table cells | `←` `→` `↑` `↓`, `Home`, `End`, `PageUp`, `PageDown` |
| Move by word | `Ctrl+←`, `Ctrl+→` |
| Jump to start / end of file | `Ctrl+Home`, `Ctrl+End` |
| Extend selection | `Shift` + movement keys, mouse drag, double-click (word), triple-click (line) |
| Select all / Copy | `Ctrl+A`, `Ctrl+C` (`Ctrl+Insert`) |
| Scroll viewport without moving caret | `Ctrl+↑`, `Ctrl+↓`, `Alt+PageUp`, `Alt+PageDown` |
| Horizontal scroll | `Shift` + Mouse Wheel (or touchpad horizontal swipe) |

---

## Performance

Measured on Windows 11 Pro (Intel Xeon W-2255, NVIDIA Quadro P400, release build with Thin LTO). Cold process creation to first presented frame, median of 10 runs:

| Workload | File Size | Open & Sniff | First Frame Presented | Layout & Paint Slice |
| --- | ---: | ---: | ---: | ---: |
| Empty window | — | — | **518–526 ms** | 8–13 ms |
| `sample.md` (Rendered Markdown) | 28 KB | 0.4 ms | **538 ms** | 29–35 ms |
| `gbk.csv` (GBK CSV Table) | 72 KB | 0.7 ms | **527–532 ms** | 12–17 ms |
| `minified.json` (Single-line JSON) | 30 MB | 16.0 ms | **535–540 ms** | 20–23 ms |
| `big.csv` (32.4M rows, mmap CSV Table) | **2.0 GB** | **5.8 ms** | **551–567 ms** | 14–20 ms |

- **Why file size barely changes startup:** Files open on a parallel worker thread while Direct3D and DirectWrite initialize; the first frame only reads and shapes the visible screenful.
- **Why network code never slows launch:** `winhttp.dll` is loaded dynamically via `LoadLibraryExW` seconds after the first frame is already on screen, keeping network libraries completely out of the executable's static PE import table.

---

## Project Status & Roadmap

Blikpad is currently a fast, read-only local viewer with full caret navigation, text selection, lossless source copy, and line jumping. Planned next milestones:

- **In-File Search (`Ctrl+F`)** — literal and case-insensitive streaming search across gigabyte memory-mapped files without blocking scrolling.
- **Lightweight Editing (`Ctrl+S`)** — piece-table buffer over immutable `FileBytes` with atomic save and encoding/newline preservation.
- **Single-Instance & Optional Resident Quick-Launch** — sub-50 ms window creation when opening files from Explorer.
