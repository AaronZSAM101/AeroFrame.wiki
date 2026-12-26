# 照片库扫描与忽略规则

AeroFrame 在启动时扫描照片目录，之后每次刷新列表会重新扫描。扫描器只按**文件扩展名**判断是不是照片，所以各文件系统自动生成的隐藏元数据文件，只要带了和照片一样的后缀，就会被当成照片收进图库；缩略图又解不出图像，画廊里便多出一批打不开的「假照片」。本文说明扫描范围，以及哪些名字会被自动忽略。

## 扫描范围

- 支持 JPG / JPEG / PNG / TIFF / TIF / WebP，以及相机 RAW（CR2 / CR3 / NEF / ARW / DNG 等，完整列表见 `backend/src/decode.rs` 的 `RAW_EXTS`）。
- 从照片目录向下最多扫描 3 层子目录。
- 不跟随软链接：软链接目录不进入，软链接文件不作为照片。
- 应用自己的状态与回收站目录始终忽略：`.photo_viewer`、`.photo_viewer_*`、`.trash`，以及所有以 `@` 开头的名字（群晖 `@eaDir`、QNAP `@Recycle` / `@Recently-Snapshot` 等）。

## 自动忽略的系统元数据

判断依据是**路径里的每一段名字**（目录名和文件名都算）：命中即整个目录不进入、该文件不作为照片，同时也不能通过接口直接访问。匹配不区分大小写，兼容 Windows / SMB 共享上的大小写变体。

| 来源 | 典型名字 | 说明 |
| --- | --- | --- |
| macOS / AFP / SMB | `._IMG_1234.JPG`、`__MACOSX/`、`.AppleDouble/`、`.DS_Store`、`.Spotlight-V100/`、`.fseventsd/`、`.Trashes/`、`.apdisk`、`Icon⏎` | `._<原名>` 是 AppleDouble 资源分叉文件，把照片复制到 exFAT / NTFS / SMB 等不支持扩展属性的文件系统时生成，**扩展名与原片完全相同**，是最常见的假照片来源；`__MACOSX/` 是 macOS 打包 ZIP 时放入的同一类文件 |
| Windows | `Thumbs.db`、`ehthumbs.db`、`ehthumbs_vista.db`、`desktop.ini`、`$RECYCLE.BIN/`、`System Volume Information/` | 缩略图缓存、文件夹配置、卷回收站与系统卷信息 |
| Linux / freedesktop | `.directory`、`.thumbnails/`、`.Trash-<uid>/`、`lost+found/` | `.thumbnails/` 里是哈希命名的 PNG / JPEG 缓存 |
| 群晖 NAS | `@eaDir/`（已由 `@*` 覆盖）、`#recycle/`、`SYNOPHOTO_THUMB_*.jpg` | Photo Station 在 `@eaDir/<原文件名>/` 下生成 `SYNOPHOTO_THUMB_B/L/M/S/XL.jpg` 等**真实 JPEG 缩略图**；这类名字即使被单独复制到照片根目录，也会按 `SYNOPHOTO_` 前缀排除 |
| QNAP NAS | `@__thumb/`、`@thumbnail/`、`01.@__thumbnail/`、`.@__thumb/`、`*.@__thumb`、`.@__qini/`、`.@upload_cache/`、`.streams/` | QuMagie / Multimedia Console 的缩略图缓存是真实 JPEG，且目录名有数字前缀、`.@` 前缀和文件名后缀等多种变体；纯 `@` 开头的已由上面的保留规则覆盖 |
| 云同步 / 照片软件 | `.dropbox*`、`.nomedia`、`.BridgeCache*`、`.picasa.ini`、`*.icloud` | `.icloud` 是 iCloud Drive 仅在线文件的占位符，内容只是 plist，不是照片 |

同一套规则也用于目录筛选（按目录过滤时不会出现这些缓存目录）和直链读取（旧缓存里残留的元数据路径拿不到照片内容）。完整清单见 `backend/src/paths.rs` 的 `METADATA_NAMES` 与 `is_metadata_component`。

## 不会当作元数据过滤

规则只排除确证由系统或软件生成的名字，不按「点开头 = 隐藏」一刀切，避免误杀真实照片：

- 普通以点开头的文件（例如 `.hidden.jpg`）仍按扩展名判断，会正常出现在图库里。
- `.picasaoriginals/` 里是 Picasa 编辑前的**原片**，属于用户照片。
- `*.lrdata` / `*.lrcat` 是 Lightroom 私有容器，不含独立的 `.jpg`；`Thumbs.db` / `.DS_Store` 等也不带图片后缀，本来就进不了图库（但作为路径名仍会被拒绝访问）。
- QNAP `@__thumb/` 里的缩略图常叫 `default<原名>.jpg`、`s100<原名>.jpg`，这类前缀太通用，只靠目录名排除，不按文件名猜测。

## 排查

**Q：画廊里出现 `._` 开头、打不开的假照片？**  
A：旧版本不会过滤 AppleDouble 文件，升级到包含该修复的版本后，点一次刷新列表即可；这些文件仍留在磁盘上，AeroFrame 不会删除它们。想彻底清理，可在照片目录里删除 `._*` 和 `__MACOSX/`（群晖 / QNAP 上建议先确认不是系统正在使用的目录）。

**Q：群晖或 QNAP 上照片被重复显示成好几张？**  
A：通常是 NAS 缩略图缓存被扫进了图库，例如 `@eaDir/*/SYNOPHOTO_THUMB_*.jpg` 或 `@__thumb/*.jpg`。这些目录已被忽略；若仍出现，确认照片目录挂载的是真实共享文件夹，且缓存目录名没有超出上表列出的变体。

**Q：我的照片不见了？**  
A：先确认扩展名在支持列表内、目录层级不超过 3 层、不是软链接，且文件名不属于上表的元数据命名。
