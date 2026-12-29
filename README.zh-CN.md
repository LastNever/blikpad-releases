<div align="center">
  <img src="assets/logo.png" width="84" height="84" alt="Blikpad 图标" />
  <h1>Blikpad（瞥页）</h1>
  <p><strong>双击任何文件，半秒内打开。</strong><br/>基于 Rust 与 GPUI 原生硬件加速的 Windows 全能本地文件查看与轻量编辑器 —— 一站式秒开 <strong>Word、PowerPoint、PDF、Excel、CSV、Parquet、Markdown、代码、日志、图片（含内置编辑器）与压缩包</strong>。</p>

  <p>
    <a href="README.md">English</a> · <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="最新版本" />
    </a>
    <img src="https://img.shields.io/badge/平台-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="平台：Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/首帧启动-~475%E2%80%93495%20ms-14b8a6" alt="首帧耗时：约 475–495 ms" />
    <img src="https://img.shields.io/badge/内核-Rust%20%2B%20GPUI-334155" alt="Rust + GPUI" />
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe"><strong>⬇ 下载 Windows 安装版 (x64)</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/LastNever/blikpad-releases/releases">历史版本与 SHA-256 校验值</a>
  </p>
</div>

<br/>

<p align="center">
  <img src="docs/images/preview-markdown.png" width="100%" alt="Blikpad 融合暗色主题标题栏、左侧 Markdown 大纲导航侧栏与富排版预览" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-csv.png" width="100%" alt="Flexoki Light 主题下的多工作表 Excel 与 CSV/Parquet 虚拟化表格视图" />
      <p align="center"><sub><strong>CSV / Parquet / Excel 虚拟化表格</strong> —— 还原 Excel 原生样式、固定表头与行号列、筛选排序与拖拽调宽，数千万行数据即时滚动。</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Tokyo Night 主题下的 Rust 语法高亮、顶部搜索栏与命中高亮" />
      <p align="center"><sub><strong>原位编辑与全文流式搜索（<code>Ctrl+F</code>）</strong> —— 支持 36 种语法高亮、SIMD 加速检索、中文输入法、撤销重做与无损原子保存。</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-settings.png" width="100%" alt="Catppuccin Mocha 主题下的多页可搜索设置中心" />
      <p align="center"><sub><strong>多页可搜索设置中心（<code>Ctrl+,</code>）</strong> —— 主题、字体、界面字号、文件关联与自动更新多窗口实时同步，配置无损写回 <code>settings.toml</code>。</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-icons.png" width="100%" alt="Windows 资源管理器中的多尺寸专属文件图标" />
      <p align="center"><sub><strong>分类专属图标与 Win11 一级右键菜单</strong> —— 单文件内嵌 13 组多尺寸（<code>256px</code>–<code>16px</code>）高清图标，并原生集成 Windows 11 一级右键菜单。</sub></p>
    </td>
  </tr>
</table>

---

## 支持格式一览

| 类别 | 扩展名 | 核心体验 |
| --- | --- | --- |
| **Office 与 PDF** | `.docx`、`.pptx`、`.ppt`、`.ppsx`、`.potx`、`.pdf` | 可编辑 Word（横纵合并单元格表格、可点击表单复选框、保样式无损回写）；原生 PowerPoint 阅读与 `F5` 沉浸放映；Windows 原生连续滚动 PDF，带书签目录与文本高亮检索 |
| **数据表与电子表格** | `.xlsx`、`.xls`、`.xlsm`、`.xlsb`、`.ods`、`.csv`、`.tsv`、`.parquet`、`.pq` | 多工作表 Excel 还原原生字体/颜色/框线/合并单元格；数 GB CSV/TSV 零拷贝秒开；轻量 Parquet 按需列投影；支持筛选、排序与表头拖拽调宽 |
| **Markdown 与文稿** | `.md`、`.markdown`、`.txt`、`.log` | 即时富排版 + 可折叠大纲、原生 Mermaid 流程图/状态图/ER 图/时序图、2D LaTeX 公式、可点击任务复选框、内联 PNG/SVG 图片与一键导出 PDF（`Ctrl+Shift+E`） |
| **代码与配置** | 36 种格式（`.rs`、`.py`、`.ts`、`.js`、`.go`、`.c`/`.cpp`、`.java`、`.json`、`.jsonl`、`.toml`、`.yaml`、`.xml`、`.sql`、`.sh`、`.ps1`、`Dockerfile` 等） | 视口级语法高亮、`Ctrl+滚轮` 缩放、`32 MiB` 内完整中文 IME 原位编辑与原子保存、超大日志与 30 MB 单行 JSON 零拷贝 `mmap` 流畅浏览 |
| **图片（看图 + 编辑）** | `.png`、`.jpg`、`.jpeg`、`.webp`、`.gif`、`.bmp`、`.ico`、`.svg` | 硬件加速秒开看图，内置非破坏性**图片编辑器**：裁剪、旋转/翻转、画笔、荧光笔、直线、箭头、矩形/椭圆、马赛克、中文 IME 文字标注、撤销重做、剪贴板复制与原子保存 |
| **压缩包免解压** | `.zip`、`.rar`（RAR4/RAR5）、`.7z`、`.tar`、`.tar.gz`、`.tgz`、`.gz` | 无需解压落盘即可浏览可折叠目录树，内存秒开预览包内文本/图片/Office/PDF/PPTX，并支持安全单文件或全量提取 |
| **未知二进制兜底** | `.bin`、`.dat`、`.rom`、`.hex`、`.wasm`、`.exe`、`.dll`、`.sqlite` 及任意未知二进制 | 零拷贝只读 Hex + ASCII 检视器，自动识别 20+ 种常见文件头魔数（可在插件页停用或由外部插件覆写） |

---

## 为什么做 Blikpad？

双击一个文件，不论它是 Word 合同、20 页 PowerPoint 汇报、PDF 技术手册、要随手打码批注的截图、`.rar` 压缩包、多工作表 `.xlsx` 报表、列式压缩的 `.parquet` 数据集、压成一行的 30 MB JSON，还是 2 GB 的生产环境 CSV 导出表，都应该**半秒内直接看到内容**。

重型 Office 套件与 IDE 打开单个文件前要加载启动画面、工作区、扩展宿主和语言服务；系统自带工具分散在七八个风格各异的小程序里，遇到宽表 CSV、Parquet 或超长单行还会直接卡死或打不开。

**Blikpad（瞥页）** 把**冷启动首帧速度**与**严格受限于视口的每帧开销**作为底层铁律：

- **无 Electron、无 WebView、无重型 Node 插件宿主**：直接基于 Direct3D 11 与 DirectWrite 硬件加速渲染，采用零冷启动开销的双层原生插件化架构（`blikpad-plugin-api` + 内置独立格式/存储/导出插件 crate + 按需惰性拉起的 `blikpad-plugin-host` 外部原生子进程 RPC / Windows 共享内存通道），自绘无边框标题栏与全部 36 款明暗主题浑然一体。
- **每帧开销恒定**：无论文档有十行还是三千万行，每一帧只解码、着色和排版屏幕可见区域内的文本行、单元格、PDF 页面或幻灯片。
- **混合存储与流式建索引**：`32 MiB` 以内文本文件读入内存（支持直接编辑保存，且不占用 Windows 文件锁）；更大文件采用只读内存映射（`mmap`），后台线程以 **1.3–1.9 GB/s** 建立稀疏行索引，首帧出现即可流畅阅读、跳转与搜索。

---

## 核心特性

- **Office 文档与原生 PDF（`.docx`、`.pptx`/`.ppt`、`.pdf`）**
  - **Word（`.docx`）**：原生 OOXML 富排版解析，还原字体、字号、颜色、编号列表、高保真横纵合并单元格表格（`gridSpan`/`vMerge`）、显式框线与底纹、可点击表单复选框，支持原位编辑并保留样式无损回写、大纲跳转与导出 PDF。
  - **PowerPoint（`.pptx`、`.ppt`、`.ppsx`、`.potx`）**：按页懒加载，提供单页视图（WPS 风格左侧缩略图条 + 底部演讲者备注）、连续纵向虚拟化浏览与幻灯片网格三种视图，支持全稿检索与 `F5` / `Shift+F5` 全窗口沉浸放映（`B` 黑屏、`W` 白屏、`N` 提词备注）。
  - **PDF（`.pdf`）**：基于 Windows 原生 `Windows.Data.Pdf` 连续多页虚拟化滚动（零额外 PDF 动态库、零启动负担），支持书签大纲侧栏与内嵌文本层检索及坐标高亮。
- **Markdown、36 种代码高亮与轻量编辑（`Alt+V`、`Ctrl+S`、`Ctrl+Shift+E`）**
  - **Markdown 富预览**：标题、行内样式、可点击链接与可点击任务复选框、自适应多行折行表格、内联 PNG/SVG 图片、原生 **Mermaid** 图表（含超宽自动蛇形折排与多行边标签的流程图、状态图、ER 图、时序图）、**2D LaTeX 公式**、可折叠大纲侧栏（`Ctrl+Shift+O`）及一键导出 PDF（`Ctrl+Shift+E`）。预览模式下直接编辑时，光标所在行自动展开原始 Markdown 标记。
  - **原位编辑与无损原子保存**：支持新建空白文档（`Ctrl+N`）或直接编辑 `32 MiB` 以内的任意文本文件，完整支持中文输入法（IME 预编辑组合与候选框定位）、剪切/复制/粘贴、按词删除、多步撤销/重做（`Ctrl+Z` / `Ctrl+Y`）、未保存圆点标记（`●`）；保存时先写临时文件再原子重命名，严格保留原文件**编码**（`UTF-8`、`UTF-16 LE/BE`、`GB18030`）、**BOM** 与 **换行符**（`LF` / `CRLF`）。
- **CSV / Parquet / Excel 高性能虚拟化表格（`Alt+V`）**
  - **CSV / TSV**：基于 RFC 4180 零拷贝字段切分，仅采样开头 64 行即可亚毫秒推断表头、列宽与数值对齐，2 GB 大表秒开即滚。
  - **Apache Parquet**：直接基于精简 `parquet` 列式读取器（不引入庞大的 `arrow-*` 运行时），二分定位 RowGroup 并**仅按需投影解压屏幕水平可见列**（支持 Snappy、Zstd、LZ4、Brotli、Gzip）。
  - **Excel 工作簿**：按工作表懒加载并配备底部多工作表标签栏，还原 Excel 原生字体、字号、字色、框线、合并单元格、自动换行与行高，并支持筛选、表头排序、拖拽调宽与 `Ctrl+滚轮` 缩放。
- **看图与内置非破坏性图片编辑器**
  - 硬件加速秒开 `.png`、`.jpg`、`.jpeg`、`.webp`、`.gif`、`.bmp`、`.ico`、`.svg`，内置完整**图片编辑器**：裁剪、顺/逆时针 90° 旋转与翻转、画笔、荧光笔、直线、箭头、矩形/椭圆、马赛克、中文 IME 抗锯齿文字标注、64 步撤销重做、剪贴板复制与原子保存。
- **压缩包免解压浏览与内存预览**
  - 直接打开 `.zip`、`.rar`（RAR4/RAR5）、`.7z`、`.tar`、`.tar.gz`/`.tgz`、`.gz` 压缩包，无需解压即可展开/折叠目录树、在内存中直接预览 `64 MiB` 以内的嵌套文件（支持文本、图片、Word、PDF、PPTX 等），并提供带路径穿越防护的单文件或全量提取。
- **多标签工作区、流式检索与 Windows 11 深度集成**
  - 多文档标签页、左侧常驻功能栏与统一目录/大纲/压缩包侧栏（`Ctrl+B`）、相同文件跨进程防重开唤醒、多窗口配置实时同步、顶栏内嵌 SIMD 全文流式搜索（`Ctrl+F`）、**36 款内置主题** + 多页可搜索设置中心（`Ctrl+,`，支持全局界面字号与分类文件关联实时配置）、**Windows 11 一级右键菜单**（`blikpad_shell_ext.dll`）、**13 组多尺寸内嵌图标**，以及首帧 3 秒后动态加载 `winhttp.dll` 并校验 `SHA-256` 的零启动开销自动更新。

---

## 下载与安装

下载并运行 **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)**（支持 Windows 10 / 11 64 位）：

- **默认当前用户安装**（`%LOCALAPPDATA%\Programs\Blikpad`）：安装与后续后台自动更新均无需弹出管理员 UAC 确认框（安装向导中亦可选为所有用户安装）。
- **Windows 11 一级右键菜单 + 经典右键菜单**：通过稀疏 MSIX 扩展 `blikpad_shell_ext.dll` 直接在 Windows 11 一级右键菜单（以及经典右键菜单）中提供 **“用 Blikpad 打开”**，支持文件、文件夹及文件夹空白处。
- **13 组分类专属图标与可选文件关联**：内嵌主程序与 12 类文件专属高清图标（`Markdown`、`CSV`、`电子表格`、`Parquet`、`配置`、`代码`、`纯文本`、`Word`、`PDF`、`图片`、`压缩包`、`PowerPoint`）。默认仅勾选文本/数据/代码关联，Office、PDF、图片与压缩包仅写入“打开方式”候选，绝不强抢默认打开程序，需要时可在安装向导或 **设置中心 → 文件与同步** 一键勾选。
- **命令行直达**：自动加入用户 `PATH`，可在任意终端直接打开文件或目录：

```powershell
blikpad .\README.md
blikpad .\proposal.docx
blikpad .\deck.pptx
blikpad .\datasets\telemetry.parquet
blikpad .\project-folder
```

---

## 配置目录与跨设备同步

Blikpad 采用标准安装版目录分离设计，将**纯文本用户配置**与**本机程序及更新缓存**彻底解耦，你可以直接把 `%APPDATA%\Blikpad` 放入 Git、Syncthing、OneDrive、坚果云或 Chezmoi 在多台电脑之间无感同步：

| 路径 | 内容说明 | 是否适合跨设备同步 |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | 主题、界面语言、字体、界面与正文字号、视图默认项与自动更新开关 | **推荐同步** —— 纯 TOML 文本，自动保留注释与排版 |
| `%APPDATA%\Blikpad\themes\` | 用户自定义 `.json` 主题（同名时优先于内置主题） | **推荐同步** —— 轻量 JSON 文件 |
| `%APPDATA%\Blikpad\state.json` | 上次窗口位置、所在显示器及主题加速缓存 | 可选（本机窗口状态，缺失时自动重建） |
| `%LOCALAPPDATA%\Programs\Blikpad\` | 主程序 `blikpad.exe`、右键扩展 DLL 与卸载程序 | **不纳入同步** —— 由安装器与自动更新维护 |
| `%LOCALAPPDATA%\Blikpad\plugins\` | 已安装的外部 `.bpk` 原生插件与 `plugins-index.json` 索引缓存 | **不纳入同步** —— 平台二进制文件，启动单次读索引零扫描 |
| `%LOCALAPPDATA%\Blikpad\updates\` | 后台待生效的安装包暂存目录 | **不纳入同步** —— 本机临时缓存，升级后自动清理 |

升级覆盖安装或卸载程序时，**绝不会覆盖或删除** `%APPDATA%\Blikpad` 中的用户配置与自定义主题。

### `settings.toml` 配置示例

所有字段均可在软件内 **设置中心（`Ctrl+,`）** 可视化调整，也可直接编辑 `%APPDATA%\Blikpad\settings.toml`：

```toml
theme = "Catppuccin Mocha"   # 省略时跟随系统明暗外观
language = "zh-CN"           # 支持 "zh-CN" 与 "en"，省略时自动跟随系统语言

[font]
ui = "Segoe UI"                      # 界面字体，省略时取系统界面字体
ui_size = 16                         # 全局界面基础字号（像素，10 – 28）
prose = "Microsoft YaHei UI"         # Markdown、Word 与纯文本正文字体
code = "Cascadia Mono"               # 代码、日志与表格等宽字体（默认 Consolas）
fallbacks = ["Microsoft YaHei UI"]   # 主字体缺字时依次回退的字体列表

[editor]
prose_font_size = 15
code_font_size = 13
line_height = 1.6     # 行高倍数（1.0 – 3.0）
tab_size = 4          # 制表符宽度（1 – 16）
line_numbers = true   # 代码与数据文件是否显示行号栏

[view]
default_rendered_mode = true   # Markdown 默认进入富预览、CSV/TSV 默认进入表格视图
markdown_outline = true        # 打开 Markdown 文档时默认展开左侧大纲侧栏
soft_wrap_code = false         # 代码、配置与日志默认关闭自动换行

[update]
enabled = true        # 默认开启后台自动下载校验更新；设为 false 关闭

[sync]
# remote_uri = "file:///D:/OneDrive/BlikpadSync" # 或 "webdavs://dav.example.com/blikpad"（冲突保留双份双向配置同步）

[plugins]
auto_resolve_conflicts = true   # 启用扩展名重叠的插件（如自定义 .xlsx）时自动按扩展名接管，不误伤原插件其余格式
auto_disable_shadowed = true    # 当非核心插件的全部扩展名都被完全覆盖时自动暂停，停用覆盖插件后自动恢复
disabled = []                   # 可选：用户停用的插件 ID 列表（如 ["builtin.format.pdf"]）
# marketplace_url = "https://lastnever.github.io/blikpad-registry/index.json" # 自定义静态插件市场索引地址
# [plugins.extension_overrides] # 按扩展名显式指定接管插件（如 xlsx = "community.my-xlsx"）
# [plugins.scheme_overrides]    # 按云盘/存储协议显式指定接管插件（如 webdav = "official.storage.webdav"）
```

---

## 快捷键一览

| 操作 | 按键 |
| --- | --- |
| 新建空白文档 / 打开文件 / 打开文件夹 | `Ctrl+N`、`Ctrl+O`、`Ctrl+Alt+O` |
| 关闭当前标签页 | `Ctrl+W` |
| 保存 / 另存为 / 导出 PDF | `Ctrl+S`、`Ctrl+Shift+S`、`Ctrl+Shift+E` |
| 页内查找 / 下一个 / 上一个命中 | `Ctrl+F`、`F3`（或 `Enter`）、`Shift+F3`（或 `Shift+Enter`） |
| 跳转到指定行号或数据行 | `Ctrl+G`（或点击底部状态栏行列号） |
| 展开/收起左侧栏 / 切换大纲 | `Ctrl+B`、`Ctrl+Shift+O` |
| 打开设置中心 | `Ctrl+,` |
| 切换 预览 / 表格 与 源码视图 | `Alt+V` |
| 切换自动换行 | `Alt+Z` |
| 缩放视图（文本、表格、PDF、图片、PPT） | `Ctrl+滚轮`、`Ctrl+=`、`Ctrl+-`、`Ctrl+0` |
| PowerPoint 沉浸放映（从头 / 从当前页） | `F5`、`Shift+F5`（`B` 黑屏、`W` 白屏、`N` 备注、`Esc` 退出） |
| 撤销 / 重做 | `Ctrl+Z`、`Ctrl+Y`（或 `Ctrl+Shift+Z`） |
| 剪切 / 复制 / 粘贴 / 全选 | `Ctrl+X`、`Ctrl+C`、`Ctrl+V`、`Ctrl+A` |
| 移动光标 / 切换表格单元格 | `←` `→` `↑` `↓`、`Home` `End`、`PageUp` `PageDown` |
| 按词移动光标 / 按词删除 | `Ctrl+←` `Ctrl+→`、`Ctrl+Backspace` `Ctrl+Delete` |
| 跳至文件开头 / 文件末尾 | `Ctrl+Home` `Ctrl+End` |
| 仅滚屏不移动光标 | `Ctrl+↑` `Ctrl+↓`、`Alt+PageUp` `Alt+PageDown` |
| 横向滚动 | `Shift` + 鼠标滚轮（或触摸板横向滑动） |

---

## 实测性能

测试环境：Windows 11 专业版（Intel Xeon W-2255、NVIDIA Quadro P400，Release Thin-LTO 构建，`-NoActivate`）。从操作系统创建进程到首帧画面提交合成的热启动中位数：

| 打开内容 | 文件体积 | 首帧提交中位数（最小） | 其中首次布局与绘制 |
| --- | ---: | ---: | ---: |
| `sample.md`（Markdown 富预览 + 表格 + 大纲，v0.1.6） | 28 KB | **474 ms**（416 ms） | 25 ms |
| `big.csv`（3,240 万行内存映射表格，v0.1.6） | **2.0 GB** | **494 ms**（451 ms） | 22 ms |
| `metrics.xlsx`（3 工作表 Excel + 原生样式） | 122 KB | **520 ms**（417 ms） | 24 ms |
| `telemetry.parquet`（50 万行 Snappy 列式表） | 9.6 MB | **496 ms** | 20 ms |
| `minified.json`（单行压缩 JSON） | 30 MB | **493 ms** | 22 ms |
| 真实复杂 Word 表单（`.docx`，横纵合并单元格 + 多字体） | 15.5 KB | **518 ms**（504 ms） | 19 ms |
| `demo_20slides.pptx`（20 页 PPTX + 左侧缩略图条） | 18.1 KB | **629 ms**（549 ms） | 27 ms |
| `demo_bundle.rar`（RAR5 压缩包 + 折叠目录树） | 18.2 KB | **649 ms**（559 ms） | 22 ms |

- **为什么大文件与复杂文档依然半秒开**：文件打开与显卡驱动预热、DirectWrite 字体初始化并行执行；Parquet 仅抽样 64 行并只解压屏幕可见列，Excel 仅懒加载当前活动工作表，PPTX 与 PDF 仅按视口懒渲染可见页。
- **为什么自动更新不影响毫秒级启动**：`winhttp.dll` 绝不进入可执行文件的 PE 静态导入表，仅在首帧显示完成 3 秒后由后台按需调用 `LoadLibraryExW` 动态加载。

---

## 路线图与格式优先级

Blikpad `v0.1.7` 已覆盖日常文档、电子表格、代码日志、图片编辑与压缩包的一站式秒开。后续规划如下：

### 下一批格式优先级
- **P0 · 系统解码音视频播放** —— 直接调用 Windows 原生 Media Foundation 硬件/系统解码器实现轻量播放，不捆绑臃肿的 FFmpeg 软解库，不拖慢冷启动。

### 核心体验里程碑
- **双层原生插件生态、云盘与双向同步（v0.1.7 已落地）** —— 内置未知二进制零拷贝 Hex/魔数兜底插件（`builtin.format.hex`）、冲突保留双份双向配置同步插件（`builtin.sync.bidirectional`）、按需惰性拉起的外部原生子进程宿主（`blikpad-plugin-host`，长度前缀 JSON RPC v1 + > 256 KiB Windows 共享内存 SHM 零拷贝）、`blikpad-ext-sdk`、官方外部 `.bpk` 插件（`blikpad-ext-hex` 与支持 `webdav://`/`webdavs://` 读写回存的 `blikpad-ext-webdav`）、`.bpk` 打包与静态市场清单校验器、`--dev-plugin <dir>` 热调试均已全部实现；后续抽离独立公开仓 `LastNever/blikpad-sdk` 与 `LastNever/blikpad-registry` 并扩展极空间 NAS / S3 / SFTP 云盘插件。
- **超大内存映射文件的增量编辑** —— 基于 Piece Table 在不重写数 GB 缓冲区的前提下编辑超大文件。
- **正则表达式检索与批量替换（`Ctrl+H`）** —— 在现有 SIMD 流式搜索引擎之上扩展正则模式与查找替换。
- **可选单实例秒级唤醒** —— 复用已初始化图形设备实现 50 ms 内新开窗口。

### 明确不做的边界（守住轻量与速度）
- **不做 WebView / Node 重型 IDE 插件宿主与语言服务（LSP）。**
- **不把重型专业 CAD / 工程私有格式（如 `DWG`）捆绑进主程序。**
- **不内置高体积/专利受限的软解视频编码器（如 `HEVC` 软解）与庞大的 `arrow-*` 运行时依赖族。**
