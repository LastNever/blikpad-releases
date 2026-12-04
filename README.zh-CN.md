<div align="center">
  <img src="assets/logo.svg" width="84" height="84" alt="Blikpad 图标" />
  <h1>Blikpad（瞥页）</h1>
  <p><strong>秒开的 Windows 本地文本、Markdown、代码与超大 CSV 查看器。</strong><br/>基于 Rust 与 GPUI 原生硬件加速构建。</p>

  <p>
    <a href="README.md">English</a> · <strong>简体中文</strong>
  </p>

  <p>
    <a href="https://github.com/LastNever/blikpad-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/LastNever/blikpad-releases?label=release&color=0ea5e9" alt="最新版本" />
    </a>
    <img src="https://img.shields.io/badge/平台-Windows%2010%20%2F%2011%20(x64)-1e293b" alt="平台：Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/首帧启动-~500%20ms-14b8a6" alt="首帧耗时：约 500 ms" />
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
  <img src="docs/images/preview-markdown.png" width="100%" alt="Blikpad 渲染 Markdown 富排版、围栏代码高亮、任务列表与对齐表格" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/preview-csv.png" width="100%" alt="Flexoki Light 主题下的虚拟化 CSV 表格视图" />
      <p align="center"><sub><strong>CSV / TSV 虚拟化表格</strong> —— 固定表头与行号列、自动采样列宽、数值右对齐，数千万行数据即时滚动。</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/preview-code.png" width="100%" alt="Tokyo Night 主题下的 Rust 代码语法高亮" />
      <p align="center"><sub><strong>视口级语法高亮</strong> —— 支持 33 种常见代码与数据格式、内置 36 款主题，零启动负担。</sub></p>
    </td>
  </tr>
</table>

---

## 为什么做 Blikpad？

双击一个文件，不论它是几 KB 的 `README.md`、压成一行的 30 MB JSON，还是 2 GB 的生产环境 CSV 导出表，都应该**立刻看到内容**。

重型 IDE 打开单个文件前要先加载工作区、扩展宿主和语言服务；系统自带的记事本虽然轻快，却把 Markdown 退化成满屏符号、把宽表 CSV 挤成难以辨认的逗号文本，遇到超长单行或 GB 级日志还会直接卡死。

**Blikpad（瞥页）** 把**冷启动首帧速度**与**严格受限于视口的每帧开销**作为底层铁律：

- **无 Electron、无 WebView、无插件宿主**：直接基于 Direct3D 11 与 DirectWrite 硬件加速渲染。
- **每帧开销恒定**：无论文件有十行还是三千万行，每一帧只解码、着色和排版屏幕可见区域内的几十行。
- **大文件流式建索引**：`32 MiB` 以内文件读入内存（不占用文件锁，绝不妨碍其他程序保存重写）；更大文件采用只读内存映射（`mmap`），后台线程以 **1.3–1.9 GB/s** 建立稀疏行索引，窗口出现第一帧即可流畅阅读和滚动。

---

## 核心特性

- **Markdown 即时富排版预览（`Alt+V`）**
  默认以清晰排版呈现分级标题、粗体/斜体/删除线、行内代码、链接、多级引用、无序/有序/任务复选框、带语法高亮的围栏代码块与像素级列对齐表格。按 `Alt+V` 或点击顶栏按钮可随时在**预览 / 源码**间切换；预览态下划词选择与 `Ctrl+C` 复制依然精确还原底层 Markdown 源码。
- **CSV / TSV 虚拟化表格视图（`Alt+V`）**
  自动识别 `.csv` 与 `.tsv`，固定顶部表头与左侧行号栏，仅读取开头最多 64 行即可在亚毫秒内推断列宽与数值右对齐属性。支持方向键切换单元格、`Ctrl+C` 复制当前单元格、`Ctrl+G` 跳转行号，或一键切回原始文本。
- **33 种代码、配置与日志语法高亮**
  按视口单遍词法着色，原生支持 Rust、Python、TypeScript、JavaScript、Go、C/C++、C#、Java、Kotlin、Swift、Ruby、PHP、Lua、SQL、Shell、PowerShell、JSON、TOML、YAML、XML、HTML、CSS、INI 及日志文件；遇到被切分的超长压缩行自动降级为纯文本极速排版。
- **超长行切分与中文编码自适应**
  超过 4,096 字节的单行自动按字符边界切分为多个显示段。原生支持 **UTF-8**（含或不含 BOM）、**UTF-16 LE/BE** 与 **GB18030 / GBK**（即使文件开头数千行全是纯英文 ASCII、后面才出现中文，也会按行自动回退至 GB18030 正确解码）。
- **36 款精选主题与系统明暗跟随**
  内置 *Catppuccin*、*Tokyo Night*、*Everforest*、*Flexoki*、*Gruvbox*、*Solarized*、*Ayu*、*Molokai* 等 36 款浅色与深色主题，默认跟随 Windows 系统明暗外观，也可在顶栏一键锁定并持久化偏好。
- **零启动开销的后台静默更新**
  窗口首帧就绪数秒后才在后台检查新版本，自动下载官方安装包并完成 `SHA-256` 与可执行文件头双重校验。校验通过后可点击顶栏 **“重启更新 vX.Y.Z”** 立即升级并恢复当前打开的文件，或直接关闭软件在退出时静默完成覆盖升级。

---

## 下载与安装

下载并运行 **[`BlikpadSetup-x64.exe`](https://github.com/LastNever/blikpad-releases/releases/latest/download/BlikpadSetup-x64.exe)**（支持 Windows 10 / 11 64 位）：

- **默认当前用户安装**（`%LOCALAPPDATA%\Programs\Blikpad`）：安装与后续后台自动更新均无需弹出管理员 UAC 确认框（安装向导中亦可选为所有用户安装）。
- **资源管理器右键菜单**：自动集成 **“用 Blikpad 打开”** 右键入口。
- **Windows“打开方式”候选注册**：为常见文档、表格、配置与代码扩展名登记打开方式候选，不强行篡改系统原有默认关联。
- **命令行直达**：自动加入用户 `PATH`，可在任意终端直接打开文件：

```powershell
blikpad .\README.md
blikpad .\logs\production-2026.csv
```

---

## 配置目录与跨设备同步

Blikpad 采用标准安装版目录分离设计，将**纯文本用户配置**与**本机程序及更新缓存**彻底解耦，你可以直接把 `%APPDATA%\Blikpad` 放入 Git、Syncthing、OneDrive、坚果云或 Chezmoi 在多台电脑之间无感同步：

| 路径 | 内容说明 | 是否适合跨设备同步 |
| --- | --- | --- |
| `%APPDATA%\Blikpad\settings.toml` | 字体、字号、主题选择、界面语言与阅读器设置 | **推荐同步** —— 纯 TOML 文本，自动保留注释与排版 |
| `%APPDATA%\Blikpad\themes\` | 用户自定义 `.json` 主题（同名时优先于内置主题） | **推荐同步** —— 轻量 JSON 文件 |
| `%APPDATA%\Blikpad\state.json` | 上次窗口位置、所在显示器及主题加速缓存 | 可选（本机窗口状态，缺失时自动重建） |
| `%LOCALAPPDATA%\Programs\Blikpad\` | 主程序 `blikpad.exe` 与卸载程序 | **不纳入同步** —— 由安装器与自动更新维护 |
| `%LOCALAPPDATA%\Blikpad\updates\` | 后台待生效的安装包暂存目录 | **不纳入同步** —— 本机临时缓存，升级后自动清理 |

升级覆盖安装或卸载程序时，**绝不会覆盖或删除** `%APPDATA%\Blikpad` 中的用户配置与自定义主题。

### `settings.toml` 配置示例

`%APPDATA%\Blikpad\settings.toml` 中的所有字段均可按需省略：

```toml
theme = "Catppuccin Mocha"   # 省略时跟随系统明暗外观；在顶栏切换主题时会自动回写此项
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

[update]
enabled = true        # 默认开启后台自动下载校验更新；设为 false 关闭
```

---

## 快捷键一览

| 操作 | 按键 |
| --- | --- |
| 打开文件 | `Ctrl+O` |
| 跳转到指定行 | `Ctrl+G`（或点击底部状态栏行列号） |
| 切换 预览 / 表格 与 源码视图 | `Alt+V` |
| 切换自动换行 | `Alt+Z` |
| 移动光标 / 切换表格单元格 | `←` `→` `↑` `↓`、`Home` `End`、`PageUp` `PageDown` |
| 按词移动光标 | `Ctrl+←`、`Ctrl+→` |
| 跳至文件开头 / 文件末尾 | `Ctrl+Home`、`Ctrl+End` |
| 扩展文本选区 | `Shift` + 移动键、鼠标拖选、双击选词、三击选整行 |
| 全选 / 复制原文 | `Ctrl+A`、`Ctrl+C`（或 `Ctrl+Insert`） |
| 仅滚屏不移动光标 | `Ctrl+↑` `Ctrl+↓`、`Alt+PageUp` `Alt+PageDown` |
| 横向滚动 | `Shift` + 鼠标滚轮（或触摸板横向滑动） |

---

## 实测性能

测试环境：Windows 11 专业版（Intel Xeon W-2255、NVIDIA Quadro P400，Release Thin-LTO 构建）。从操作系统创建进程到首帧画面提交合成，连续 10 次启动取中位数：

| 打开内容 | 文件体积 | 打开与编码识别 | 首帧提交总耗时 | 其中首次布局与绘制 |
| --- | ---: | ---: | ---: | ---: |
| 空白主窗口 | — | — | **518–526 ms** | 8–13 ms |
| `sample.md`（Markdown 富排版预览） | 28 KB | 0.4 ms | **538 ms** | 29–35 ms |
| `gbk.csv`（GBK 编码表格视图） | 72 KB | 0.7 ms | **527–532 ms** | 12–17 ms |
| `minified.json`（单行压缩 JSON） | 30 MB | 16.0 ms | **535–540 ms** | 20–23 ms |
| `big.csv`（3,240 万行内存映射表格） | **2.0 GB** | **5.8 ms** | **551–567 ms** | 14–20 ms |

- **为什么 2 GB 大文件与空白窗口启动几乎一样快**：文件打开与显卡驱动预热、DirectWrite 字体初始化并行执行，且首帧只读取和排版当前屏幕可见区域。
- **为什么自动更新不影响毫秒级启动**：`winhttp.dll` 不进入可执行文件的 PE 静态导入表，仅在首帧显示完成数秒后由后台按需调用 `LoadLibraryExW` 动态加载。

---

## 当前阶段与后续计划

Blikpad 目前专注于极致流畅的本地阅读、光标选区、无损复制与行号跳转体验，后续版本将依次加入：

- **全文流式搜索（`Ctrl+F`）** —— 在数 GB 内存映射文件上流式检索并高亮命中项，不阻塞滚动。
- **轻量原位编辑（`Ctrl+S`）** —— 基于 Piece Table 的增量编辑缓冲区，原子保存并保持原文件编码与换行符。
- **单实例复用与可选后台快速唤醒** —— 从资源管理器连续打开文件时实现 50 ms 内极速开窗。
