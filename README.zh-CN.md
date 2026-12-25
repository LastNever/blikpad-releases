<div align="center">
  <img src="assets/logo.png" width="84" height="84" alt="Blikpad 图标" />
  <h1>Blikpad（瞥页）</h1>
  <p><strong>秒开的 Windows 本地 Markdown、代码、日志、CSV、Parquet 与 Excel 查看及轻量编辑器。</strong><br/>基于 Rust 与 GPUI 原生硬件加速构建。</p>

  <p>
    <a href="README.md">English</a> · <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="最新版本" />
    </a>
    <img src="https://img.shields.io/badge/平台-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="平台：Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/首帧启动-~490%E2%80%93525%20ms-14b8a6" alt="首帧耗时：约 490–525 ms" />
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
      <p align="center"><sub><strong>CSV / Parquet / Excel 虚拟化表格</strong> —— 固定表头与行号列、Parquet 按需列投影、Excel 多工作表切换，数千万行数据即时滚动。</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Tokyo Night 主题下的 Rust 语法高亮、顶部搜索栏与命中高亮" />
      <p align="center"><sub><strong>原位编辑与全文流式搜索（<code>Ctrl+F</code>）</strong> —— 支持 36 种格式、SIMD 加速检索、中文输入法、撤销重做与无损原子保存。</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-settings.png" width="100%" alt="Catppuccin Mocha 主题下的多页可搜索设置中心" />
      <p align="center"><sub><strong>多页可搜索设置中心（<code>Ctrl+,</code>）</strong> —— 主题、字体、字号行高、视图偏好与自动更新实时生效，配置自动写回可跨设备同步的 <code>settings.toml</code>。</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-icons.png" width="100%" alt="Windows 资源管理器中的 8 组多尺寸专属文件图标" />
      <p align="center"><sub><strong>按文件类型区分资源管理器图标</strong> —— 单文件内嵌 8 组多尺寸（<code>256px</code>–<code>16px</code>）高清图标，各类文档一目了然。</sub></p>
    </td>
  </tr>
</table>

---

## 为什么做 Blikpad？

双击一个文件，不论它是几 KB 的 `README.md`、压成一行的 30 MB JSON、带多个工作表的 `.xlsx` 报表、列式压缩的 `.parquet` 数据集，还是 2 GB 的生产环境 CSV 导出表，都应该**立刻看到内容**。

重型 IDE 打开单个文件前要先加载工作区、扩展宿主和语言服务；系统自带的记事本虽然轻快，却把 Markdown 退化成满屏符号、把宽表 CSV 挤成难以辨认的逗号文本、完全打不开 Parquet 和 Excel，遇到超长单行或 GB 级日志还会直接卡死。

**Blikpad（瞥页）** 把**冷启动首帧速度**与**严格受限于视口的每帧开销**作为底层铁律：

- **无 Electron、无 WebView、无插件宿主**：直接基于 Direct3D 11 与 DirectWrite 硬件加速渲染，自绘无边框标题栏与全部 36 款明暗主题浑然一体，告别突兀的系统原生蓝色标题框。
- **每帧开销恒定**：无论文件有十行还是三千万行，每一帧只解码、着色和排版屏幕可见区域内的几十行或可见单元格。
- **混合存储与流式建索引**：`32 MiB` 以内文本文件读入内存（支持直接编辑保存，且不占用 Windows 文件锁，不妨碍外部程序重写）；更大文件采用只读内存映射（`mmap`），后台线程以 **1.3–1.9 GB/s** 建立稀疏行索引，首帧出现即可流畅阅读、跳转与搜索。

---

## 核心特性

- **Markdown 即时富排版 + 大纲导航侧栏（`Alt+V`、`Ctrl+Shift+O`）**
  默认以清晰排版呈现分级标题、粗体/斜体/删除线、行内代码、链接、多级引用、无序/有序/任务复选框、带语法高亮的围栏代码块与像素级列对齐表格。内置可折叠的 **大纲导航侧栏**（自动提取 `#`–`######` 标题并忽略围栏代码块内的注释），随滚动高亮当前章节并支持一键跳转；在预览模式下直接编辑时，光标所在行会自动展开原始 Markdown 标记，兼顾阅读美感与顺畅改写。
- **CSV / Parquet / Excel 高性能虚拟化表格（`Alt+V`）**
  - **CSV / TSV（`.csv`、`.tsv`）**：基于 RFC 4180 零拷贝字段切分，仅采样开头 64 行即可在亚毫秒内推断表头、列宽与数值右对齐属性，2 GB 大表秒开即滚。
  - **Apache Parquet（`.parquet`、`.pq`）**：直接基于轻量 `parquet` 列式读取器构建（不引入庞大的 `arrow-*` 运行时依赖），通过 RowGroup 偏移二分定位并**仅按需投影解压屏幕水平可见列**（原生支持 Snappy、Zstd、LZ4、Brotli 与 Gzip 压缩）。
  - **Excel 工作簿（`.xlsx`、`.xls`、`.xlsm`、`.xlsb`、`.ods`）**：按工作表懒加载并配备底部多工作表标签栏，切换标签时才按需解析并缓存对应工作表。
- **全文流式搜索栏（`Ctrl+F`）**
  顶栏内嵌查找栏，支持 `Enter` / `Shift+Enter`（`F3` / `Shift+F3`）上下跳转、区分大小写（`Aa`）、全字匹配、实时命中计数与视口高亮。底层通过可随时取消的后台线程与 SIMD `memmem` 指令直接在原始字节流（含 UTF-8、GB18030 / GBK 与 2 GB `mmap` 大文件）及二进制数据表单元格上高速检索，绝不阻塞界面滚动。
- **轻量原位编辑与无损原子保存（`Ctrl+N`、`Ctrl+S`、`Ctrl+Shift+S`）**
  支持新建空白文档（`Ctrl+N`）或直接编辑 `32 MiB` 以内的任意本地文本文件，完整支持中文输入法（IME 预编辑组合与候选框精确定位）、剪切/复制/粘贴、按词删除、多步撤销/重做（`Ctrl+Z` / `Ctrl+Y`）、未保存圆点标记（`●`）与关闭前防丢提醒。保存时先写临时文件再原子重命名，严格保持原文件的**字符编码**（`UTF-8`、`UTF-16 LE/BE`、`GB18030`）、**BOM** 与 **换行符风格**（`LF` / `CRLF`）。
- **多页可搜索设置中心（`Ctrl+,`）与 36 款精选主题**
  内置成熟的四分页配置中心：**外观与主题**（内置 *Catppuccin*、*Tokyo Night*、*Everforest*、*Flexoki*、*Gruvbox*、*Solarized*、*Ayu*、*Molokai* 等 36 款主题及自定义主题目录）、**编辑与视图**（经 DirectWrite 校验的系统已安装界面/正文/等宽字体下拉选择、字号、行高、制表符宽度、默认折行与大纲开关）、**文件与同步**、**更新与关于**。所有修改实时生效并保留注释写回 `settings.toml`。
- **按文件类型区分资源管理器图标 + 零启动开销自动更新**
  `blikpad.exe` 单文件内嵌 8 组多尺寸高清图标，使 Markdown、CSV、Excel、Parquet、配置文件、源代码与纯文本日志在 Windows 资源管理器中各显专属图标。后台自动更新在首帧就绪 3 秒后才通过 `LoadLibraryExW` 动态加载 `winhttp.dll`，完成 `SHA-256` 校验后可一键重启升级或退出时静默更新。

---

## 下载与安装

下载并运行 **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)**（支持 Windows 10 / 11 64 位）：

- **默认当前用户安装**（`%LOCALAPPDATA%\Programs\Blikpad`）：安装与后续后台自动更新均无需弹出管理员 UAC 确认框（安装向导中亦可选为所有用户安装）。
- **资源管理器右键菜单**：自动集成 **“用 Blikpad 打开”** 右键入口（支持文件、文件夹及文件夹空白处）。
- **分类专属图标与“打开方式”集成**：注册 `Blikpad.Markdown`、`Blikpad.Csv`、`Blikpad.Spreadsheet`、`Blikpad.Parquet`、`Blikpad.Config`、`Blikpad.Code`、`Blikpad.Text` 七类专属 ProgId 与图标；关联常见文档、数据表与代码扩展名的同时，对 `.xlsx` / `.xls` 默认仅加入“打开方式”候选，不强抢本地 Office 默认双击关联。
- **命令行直达**：自动加入用户 `PATH`，可在任意终端直接打开文件：

```powershell
blikpad .\README.md
blikpad .\datasets\telemetry.parquet
blikpad .\reports\metrics.xlsx
```

---

## 配置目录与跨设备同步

Blikpad 采用标准安装版目录分离设计，将**纯文本用户配置**与**本机程序及更新缓存**彻底解耦，你可以直接把 `%APPDATA%\Blikpad` 放入 Git、Syncthing、OneDrive、坚果云或 Chezmoi 在多台电脑之间无感同步：

| 路径 | 内容说明 | 是否适合跨设备同步 |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | 主题、界面语言、字体字号、视图默认项与自动更新开关 | **推荐同步** —— 纯 TOML 文本，自动保留注释与排版 |
| `%APPDATA%\Blikpad\themes\` | 用户自定义 `.json` 主题（同名时优先于内置主题） | **推荐同步** —— 轻量 JSON 文件 |
| `%APPDATA%\Blikpad\state.json` | 上次窗口位置、所在显示器及主题加速缓存 | 可选（本机窗口状态，缺失时自动重建） |
| `%LOCALAPPDATA%\Programs\Blikpad\` | 主程序 `blikpad.exe` 与卸载程序 | **不纳入同步** —— 由安装器与自动更新维护 |
| `%LOCALAPPDATA%\Blikpad\updates\` | 后台待生效的安装包暂存目录 | **不纳入同步** —— 本机临时缓存，升级后自动清理 |

升级覆盖安装或卸载程序时，**绝不会覆盖或删除** `%APPDATA%\Blikpad` 中的用户配置与自定义主题。

### `settings.toml` 配置示例

所有字段均可在软件内 **设置中心（`Ctrl+,`）** 可视化调整，也可直接编辑 `%APPDATA%\Blikpad\settings.toml`：

```toml
theme = "Catppuccin Mocha"   # 省略时跟随系统明暗外观
language = "zh-CN"           # 支持 "zh-CN" 与 "en"，省略时自动跟随系统语言

[font]
ui = "Segoe UI"                      # 界面字体，省略时取系统界面字体
prose = "Microsoft YaHei UI"         # Markdown 与纯文本正文字体
code = "Cascadia Mono"               # 代码、日志与表格等宽字体（默认 Consolas）
fallbacks = ["Microsoft YaHei UI"]   # 主字体缺字时依次回退的字体列表

[editor]
prose_font_size = 15
code_font_size = 13
line_height = 1.6     # 行高倍数（1.0 – 3.0）
tab_size = 4          # 制表符宽度（1 – 16）
line_numbers = true   # 代码与数据文件是否显示行号栏

[view]
soft_wrap_prose = true    # Markdown 与纯文本默认开启自动换行
soft_wrap_code = false    # 代码、配置与日志默认关闭自动换行
outline_default = true    # 打开 Markdown 文档时默认展开左侧大纲侧栏
default_rendered = true   # Markdown 默认进入富预览、CSV/TSV 默认进入表格视图

[update]
enabled = true        # 默认开启后台自动下载校验更新；设为 false 关闭
```

---

## 快捷键一览

| 操作 | 按键 |
| --- | --- |
| 新建空白文档 / 打开文件 | `Ctrl+N`、`Ctrl+O` |
| 保存 / 另存为 | `Ctrl+S`、`Ctrl+Shift+S` |
| 页内查找 / 下一个 / 上一个命中 | `Ctrl+F`、`F3`（或 `Enter`）、`Shift+F3`（或 `Shift+Enter`） |
| 跳转到指定行号或数据行 | `Ctrl+G`（或点击底部状态栏行列号） |
| 展开 / 收起 Markdown 大纲侧栏 | `Ctrl+Shift+O` |
| 打开设置中心 | `Ctrl+,` |
| 切换 预览 / 表格 与 源码视图 | `Alt+V` |
| 切换自动换行 | `Alt+Z` |
| 撤销 / 重做 | `Ctrl+Z`、`Ctrl+Y`（或 `Ctrl+Shift+Z`） |
| 剪切 / 复制 / 粘贴 / 全选 | `Ctrl+X`、`Ctrl+C`、`Ctrl+V`、`Ctrl+A` |
| 移动光标 / 切换表格单元格 | `←` `→` `↑` `↓`、`Home` `End`、`PageUp` `PageDown` |
| 按词移动光标 / 按词删除 | `Ctrl+←` `Ctrl+→`、`Ctrl+Backspace` `Ctrl+Delete` |
| 跳至文件开头 / 文件末尾 | `Ctrl+Home`、`Ctrl+End` |
| 仅滚屏不移动光标 | `Ctrl+↑` `Ctrl+↓`、`Alt+PageUp` `Alt+PageDown` |
| 横向滚动 | `Shift` + 鼠标滚轮（或触摸板横向滑动） |

---

## 实测性能

测试环境：Windows 11 专业版（Intel Xeon W-2255、NVIDIA Quadro P400，Release Thin-LTO 构建）。从操作系统创建进程到首帧画面提交合成（`-NoActivate`），连续 10 次启动取中位数：

| 打开内容 | 文件体积 | 打开与元数据采样 | 首帧提交总耗时 | 其中首次布局与绘制 |
| --- | ---: | ---: | ---: | ---: |
| 空白主窗口 | — | — | **419–527 ms** | 16 ms |
| `sample.md`（Markdown 预览 + 大纲侧栏） | 28 KB | 0.4 ms | **521 ms** | 49 ms |
| `prose.md`（长段落 Markdown + 大纲侧栏） | 72 KB | 0.6 ms | **512 ms** | 35 ms |
| `gbk.csv`（GBK 编码表格视图） | 72 KB | 0.7 ms | **492 ms** | 15 ms |
| `metrics.xlsx`（3 工作表 Excel 报表） | 122 KB | 12.6 ms | **489 ms** | 17 ms |
| `telemetry.parquet`（50 万行 Snappy 列式表） | 9.6 MB | 10.3 ms | **496 ms** | 20 ms |
| `minified.json`（单行压缩 JSON） | 30 MB | 16.0 ms | **493 ms** | 22 ms |
| `big.csv`（3,240 万行内存映射表格） | **2.0 GB** | **6.0 ms** | **526 ms** | 21 ms |

- **为什么大文件与 Parquet/Excel 依然秒开**：文件打开与显卡驱动预热、DirectWrite 字体初始化并行执行；Parquet 仅从第 0 个 RowGroup 抽样最多 64 行并只按需解压屏幕可见列，Excel 仅懒加载当前活动工作表。
- **为什么自动更新不影响毫秒级启动**：`winhttp.dll` 不进入可执行文件的 PE 静态导入表，仅在首帧显示完成 3 秒后由后台按需调用 `LoadLibraryExW` 动态加载。

---

## 当前阶段与后续计划

Blikpad `v0.1.6` 已具备毫秒级全能本地阅读与轻量编辑能力：Markdown 原生 Mermaid 流程图（含超宽自动蛇形折排与多行边标签）/状态图/ER 图/时序图、2D LaTeX 公式、可点击任务复选框、自适应多行折行表格、可点击链接、内联图片与导出 PDF；36 种语法高亮与 `Ctrl+滚轮` 缩放；CSV/TSV、Parquet 与还原原生字体样式的多工作表 Excel（筛选排序 + 拖拽调宽）；高保真合并单元格表格、可点击表单复选框与无损回写的 Word `.docx`；原生 PowerPoint（`.pptx`/`.ppt`）阅读与沉浸放映；连续多页虚拟化滚动与书签/坐标高亮的 Windows 原生 PDF；内置**图片编辑器**（裁剪、旋转/翻转、画笔、荧光笔、直线、箭头、矩形/椭圆、马赛克、中文 IME 文字标注、撤销重做、剪贴板复制与原子保存）；以及 `zip`/`rar`/`tar`/`tar.gz`/`gz`/`7z` 压缩包免解压折叠预览，并配套 Windows 11 一级右键菜单、多文档标签页、相同文件跨进程防重开唤醒、多窗口配置实时同步、全局界面字号可配、左侧常驻功能栏、统一目录/大纲侧栏、全文流式搜索与多页设置中心。后续版本计划推进：

- **超大内存映射文件的增量编辑** —— 基于 Piece Table 在不重写数 GB 缓冲区的前提下编辑超大文件。
- **正则表达式检索与批量替换** —— 在现有流式搜索引擎之上扩展正则模式与查找替换。
- **可选单实例秒级唤醒** —— 复用已初始化图形设备实现 50 ms 内新开窗口。
- **WebDAV 跨设备同步** —— 原生对接极空间等私有云 NAS，同步笔记与 `settings.toml` 配置。
