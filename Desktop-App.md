# 桌面应用

桌面版用系统 WebView 打开与单文件版相同的网页，本地服务仍由 `backend/` 提供，不经过浏览器。当前提供 macOS 版本，Windows 和 Linux 的桌面外壳后续补齐。

在 Releases 中下载对应芯片的 DMG（推荐）或压缩包：

| 文件 | 平台 |
| --- | --- |
| `AeroFrame-Desktop-macos-arm64.dmg` | macOS 11 及以上，Apple Silicon |
| `AeroFrame-Desktop-macos-arm64.zip` | macOS 11 及以上，Apple Silicon |
| `AeroFrame-Desktop-macos-x64.dmg` | macOS 11 及以上，Intel |
| `AeroFrame-Desktop-macos-x64.zip` | macOS 11 及以上，Intel |

打开 DMG 后将 `AeroFrame Desktop.app` 拖入「应用程序」；使用 zip 时先解压，再做同样的拖入操作。首次启动如果没有保存过照片目录，会打开空图库和目录设置，可点「浏览文件夹…」或手动输入路径。关闭窗口后应用留在菜单栏；点击菜单栏图标选择「显示主窗口」「检查更新」或「退出 AeroFrame」，也可以按 Cmd+Q 退出。关闭窗口不会停止本地服务。

桌面版优先监听 `127.0.0.1:47821` 到 `47840` 之间的空闲端口，使主题、GPS 图源、浏览偏好等 `localStorage` 数据在多次启动之间保留；这些偏好与浏览器打开单文件版时按端口分开存放。照片目录、EXIF 缓存、ExifTool / Tesseract 的用法和数据目录与单文件版相同；日志位于 `~/Library/Logs/AeroFrame/app.log`。桌面应用使用 ad-hoc 签名，不依赖 Apple Developer 账号或公证。

从源码构建（Apple Silicon；Intel 将 `aarch64-apple-darwin` / `macos-arm64` 换成 `x86_64-apple-darwin` / `macos-x64`）：

```bash
npm --prefix frontend ci
python3 ops/prepare-desktop-sidecar.py --target aarch64-apple-darwin
npm --prefix desktop ci
MACOSX_DEPLOYMENT_TARGET=11.0 npm --prefix desktop run build -- --target aarch64-apple-darwin
python3 ops/package-desktop.py --target aarch64-apple-darwin --label macos-arm64
```

`prepare-desktop-sidecar.py` 会先构建前端，再构建带 `standalone` 特性的本地服务并放到 Tauri 期望的位置；前端已经构建过时可以加 `--skip-frontend`。构建需要 Node 22、Rust 1.97.1 与 Xcode Command Line Tools。产物位于 `desktop/src-tauri/target/<target>/release/bundle/macos/AeroFrame Desktop.app`，`package-desktop.py` 会生成带 SHA256 校验和的 `dist/AeroFrame-Desktop-<label>.zip` 和 `.dmg`。`.github/workflows/desktop.yml` 在 macOS 的两种架构上执行这套构建和 `verify/desktop-smoke.py`；打 `v*` 标签时把安装包附到 GitHub Release。

左上角可切换“筛图模式 / 成片模式”。进入对应模式后点击“目录”分别配置照片库，操作说明见 [筛图工作流](https://github.com/AaronZSAM101/AeroFrame/wiki/Culling)。

## 打包与分发

macOS 应用包使用 `codesign --force --deep --sign -` 做 ad-hoc 签名，校验通过后生成 zip 和包含 Applications 快捷方式的 DMG，不依赖 Apple Developer 账号、证书或公证。首次从网络下载后打开时，macOS 可能要求在「系统设置 → 隐私与安全性」中放行。

推送语义化版本标签（例如 `v0.2.0`）时，标签版本会写入应用包版本，构建产物会附到 GitHub Release。PR 和手动构建继续产出 ad-hoc 测试包，供本地验证。

## 自动更新

桌面应用启动时会在后台检查 GitHub Releases，托盘菜单里也有「检查更新」。发现比当前版本新、且带有当前架构 `AeroFrame-Desktop-macos-*.zip` 的发布时，会询问是否更新；确认后下载压缩包、校验 SHA256、解压并替换整个 `AeroFrame Desktop.app`，然后自动重启。选择「本次跳过」只跳过本次启动。更新的是整个桌面应用，内置服务和前端会一起升级，照片与设置数据保留在原位置。

当前更新源是公开仓库 `AaronZSAM101/AeroFrame`，不需要 GitHub token。启动时的自动检查只对版本号不是 `0.0.0` 的构建生效；本地默认构建 `0.0.0` 时可以用托盘菜单手动检查。自动更新依赖 Release 中提供对应 zip 和 `.sha256` 文件；如果仓库以后改为私有，需要在应用里另行增加 GitHub token 支持。

自动更新继续下载 zip 资产；DMG 用于首次安装。

自动更新只作用于 macOS 桌面应用，单文件应用和服务器版仍按各自的发布方式升级。
