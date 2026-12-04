# Blikpad（瞥页）Releases

这里是 **Blikpad（瞥页）** 的公开版本发布仓库与客户端后台自动更新源。

## 下载使用

请前往右侧 **[Releases](https://github.com/LastNever/blikpad-releases/releases/latest)** 下载最新 Windows x64 便携版：

- `blikpad-windows-x64.zip`：解压即用的单文件便携版（`blikpad.exe`）。
- `blikpad-windows-x64.exe.gz`：供 Blikpad 客户端内置后台自动更新流式下载与解压的更新包。
- `SHA256SUMS.txt`：所有发布产物的 SHA-256 校验值。

## 自动更新与校验

Blikpad 默认开启零启动开销的后台静默更新：在窗口首帧显示完成后，后台检查本仓库的最新正式版 Release，自动下载并校验 `SHA-256` 与可执行文件头。用户可点击窗口顶栏的“重启更新”按钮一键切换至新版本，或在下次关闭退出时自动完成替换。
