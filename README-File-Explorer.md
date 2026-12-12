# File Explorer 26H2 「冬季」 — Windows 11 文件资源管理器（Android 复刻）

版本：**26H2**（versionCode 4），代号 **冬季 / Winter**
包名：`com.explorer.apk`（原版进程名 `explorer.exe` → 加 `com.` 前缀、`.exe` 换成 `.apk`）
最低系统：Android 9（minSdk 26，Android 8.0 亦可安装）
技术栈：Jetpack Compose + **compose-fluent-ui**（内置 Fluent 2 控件层 + Mica/Acrylic 材质模拟）+ **Haze**（真实高斯模糊，Android 12+ 生效，低版本自动降级为透底材质）

## 26H2.1 修复（versionCode 5）

- **竖屏黑边已修**：之前 `MainActivity` 把整个界面塞进一个硬编码 16:9 的容器里居中显示，竖屏手机上就变成“上下黑边的一条横带”。现在容器删除，界面全窗口填充，横屏按设备真实比例（20:9 / 16:10 / 4:3）自适应，不再强制 16:9
- 屏幕方向三档改为「跟随设备 / 锁定横屏 / 锁定竖屏」，旧版本保存的“强制横屏”状态会在升级后一次性重置为跟随设备，避免继续被系统 letterbox
- 竖屏下命令行只显示图标（≥520dp 才带文字），标签宽度收窄，状态栏隐藏排序提示，避免按钮被挤出屏幕
- **代码编辑器语法高亮**：Python / C / C++ / C# / Java（附带 Kotlin），关键字、字符串、注释、数字、预处理指令分别着色，状态栏显示语言与行数，超过 60KB 自动回退纯文本保证输入不卡
- 代码文件图标换成 vscode-icons 的 Python / C++ / C# / Java 真实图

## 26H2 变更

- **压缩引擎换成 libarchive 1.1.7（原生，含 liblzma / libbz2 / libzstd / liblz4 / mbedtls）**：ZIP、7Z、**RAR5**、TAR、GZ、BZ2、XZ、LZ4、ZSTD、CAB、ISO、LZH、CPIO、XAR 全部由同一引擎读取与解压，commons-compress / junrar 降级为兜底；压缩包标题栏显示引擎识别出的真实格式名
- **图片查看器**：JPEG / PNG / WebP / GIF / BMP / ICO / WBMP / HEIF / HEIC / AVIF(Android 12+) 直接内置打开，支持捏合缩放、双击放大、旋转、适应窗口、EXIF 方向校正与尺寸/格式信息；无法解码时一键交给外部应用
- **主页重做**：按 26H2 的 Home 页结构做成「快速访问」磁贴（3 列）+「收藏夹」+「最近使用」三段
- **界面按 Win11 重新对表**：标签栏与命令栏统一为同一块 Mica 表面（活动标签与命令栏连成一体）、标签之间 1px 分隔线、新增地址栏刷新按钮、导航窗格 232 / 250 / 280dp 三档、详情行 34dp、选中行 3px 强调条、状态栏显示已选项目总大小、窗口按钮悬停高亮（关闭键悬停变红）
- 文件夹 / 文件类型图标全部为真实素材（flat-color-icons + vscode-icons），APK 显示包内真实应用图标

## 1.2.0 变更

- 取消强制横屏：设置内提供「跟随系统 / 强制横屏 / 强制竖屏」，运行时 `requestedOrientation` 立即切换并持久化
- 图标全部改为真实素材：文件夹（闭合 / 展开）来自 flat-color-icons 的 Windows 风格黄色文件夹，文件类型来自 vscode-icons，直接打包为 128px PNG，不再使用 Canvas 手绘渐变
- 标签页图标改为彩色文件夹，与 Win11 标签栏一致
- 文件列表区改为 Win11 的不透明内容区底色（深色 #202020 / 浅色 #FFFFFF），Mica 只保留在标签栏、命令栏、导航窗格上，消除“毛玻璃糊在文件列表后面”的违和感

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
./gradlew :app:assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

仓库内已包含签名用 keystore（`keystore/fluentexplorer.jks`，口令 `explorer11`），可直接安装。

## 屏幕适配

- 屏幕方向在「设置 → 屏幕方向」中三档切换：跟随系统 / 强制横屏 / 强制竖屏，立即生效并持久化（不再锁死横屏）
- 按 16:9 手机为主设计，平板自动加宽导航窗格（208 / 232 / 260dp 三档）
- 高度低于 430dp（手机横屏）自动进入紧凑模式：标签、命令栏、地址栏、文件行一起收窄
- 宽度 ≥ 600dp 时导航窗格常驻，窄屏为左侧滑出抽屉

## 首次启动

Android 11+ 需要在系统弹窗里授予“所有文件访问权限”；Android 9/10 直接授予存储读写权限。
未授权时可点“暂不授予”，仅浏览应用目录。

## 功能对照

| Windows 11 文件资源管理器 | 本应用 |
| --- | --- |
| 多标签页、+ 新建标签 | ✅ 每个标签独立路径 / 历史 / 选择 |
| 命令栏：新建、剪切、复制、粘贴、重命名、共享、删除 | ✅ 含禁用态与悬停态 |
| 排序 / 查看 / 更多 溢出菜单 | ✅ 二级菜单 |
| 地址栏面包屑、前进 / 后退 / 向上 | ✅ 可滚动面包屑，自动滚到当前目录 |
| 导航窗格（主页 / 快速访问 / 此电脑 / 磁盘容量条） | ✅ 手机端为抽屉式覆盖 |
| 详细信息 / 大图标 / 列表 三种视图 | ✅ 列头点击排序、图片缩略图 |
| 主页（快速访问 / 收藏夹 / 最近使用） | ✅ 26H2 Home 版式 |
| 图片查看 | ✅ 全格式内置查看器，缩放 / 双击 / 旋转 / EXIF 校正 |
| 右键菜单（文件 / 空白处两套，与 Windows 同结构） | ✅ 触屏长按 / 鼠标右键，多级子菜单 |
| “打开方式”列出全部已注册应用 | ✅ 二级菜单直接列出应用名 + 真实图标，点谁用谁，附带“选择其他应用…” |
| 文件类型图标 | ✅ 文件夹与 Office / PDF / 压缩包 / 文本 / 图片 / 音频 / 视频全部使用真实素材（vscode-icons + flat-color-icons），非 AI 绘制 |
| APK 图标 | ✅ 可解析的安装包直接取包内应用图标；损坏/加密包回退到 Android 默认图标 |
| 新建文件夹、文本文档、Word、PowerPoint、Excel、ZIP | ✅ Office 模板为真实 OOXML，可直接被 Office 打开 |
| 解压 ZIP / 7Z / RAR(含 RAR5) / TAR / GZ / BZ2 / XZ / LZ4 / ZSTD / CAB / ISO | ✅ libarchive 引擎，支持浏览压缩包、单条目提取、解压全部 |
| 压缩为 7Z / ZIP / TAR / TAR.GZ / TAR.BZ2 / TAR.XZ / TAR.ZST / TAR.LZ4 / GZ / BZ2 / XZ / ZST | ✅ 全部由 libarchive 写入，右键“压缩为”子菜单直接选格式 |
| 属性（大小、位置、时间、权限、MD5/SHA-256） | ✅ 目录大小递归统计 |
| 浅色 / 深色跟随系统 | ✅ 含手动覆盖（设置） |

## MT 管理器式能力

- 多标签 + 历史记录 + 最近访问
- 批量选择、批量重命名（查找替换 / 前后缀 / 序号）
- 压缩包内浏览与单项提取
- APK 信息面板（包名、版本、SDK、权限列表、直接安装）
- 文本 / 代码编辑器（等宽字体、换行开关、Windows 11 风格“另存为”、17 种编码任意切换）
- 隐藏文件开关、MD5 / SHA-256 校验

## 已知限制

- Root 模式需设备已 root 且 su 已授权，并在设置中手动开启“仅 Root 访问”后点隐藏入口重启（非 root 设备不显示）
- 压缩包内加密条目暂不弹密码框（libarchive 已带 mbedtls，后续可接）
- 未实现双窗格与 FTP/SMB 客户端
- TIFF / JPEG XL / SVG 平台本身没有解码器，会提示改用外部应用
- Android 11 以下没有系统级模糊，Mica 使用固定透底 + 渐变噪声近似

## 目录结构

```
app/                    应用模块（UI、文件操作、压缩、编辑器）
fluent-ui/              compose-fluent-ui：Fluent 主题、控件、菜单、Mica/Acrylic
keystore/               发布签名
```
---

## 26H2Beta1（versionCode 6）

- **Ackpine 安装引擎**：APK 安装改走 `ru.solrudev.ackpine:ackpine-ktx 0.9.4`（PackageInstaller 会话），失败才回退旧的 ACTION_VIEW 安装广播。
- **图片双击直开**：图片不再需要 右键 → 打开方式 → 照片查看器，双击即进内置查看器；扩展名表之外再以解析出的图标类型兜底，`.heic / .jxl / .dng` 等也能直接预览。
- **压缩格式全开**：`ArchiveFormat` 扩到 12 种（7Z / ZIP / TAR / TAR.GZ / TAR.BZ2 / TAR.XZ / TAR.ZST / TAR.LZ4 / GZ / BZ2 / XZ / ZST），右键“压缩为”二级菜单逐项列出并预选格式；压缩对话框按钮自动换行。
- **解压侧**：libarchive 优先，RAR / RAR5 / CAB / ISO / WIM / LZH / CPIO / XAR / DEB / RPM 等均由原生引擎处理，旧 commons-compress / junrar 仅作兜底。
- **新建文件夹修复**：`FluentDialog` 改为 86% 屏高上限 + 内容区滚动 + `imePadding()`，确认按钮固定底部，软键盘弹出不再把它顶掉。
- **添加到桌面**：长按 → 右键菜单 → “发送到” → “桌面快捷方式”，用 `ShortcutManagerCompat.requestPinShortcut` 生成桌面图钉，点开后由 `MainActivity` 的 `explorer.open_path` extra 直接定位到该文件/文件夹。
- **Root 模式**：`RootShell` 走 su 执行 `find/stat` 列举、`rm/mv/cp` 操作；设置里“仅 Root 访问”开关必须检测到已授权的 su 才可点，开启后出现隐藏按钮“进入 Root 模式（重启应用）”，点击强制重启进程，重启成功则在状态栏显示 ROOT 标记，此时列表与删除/重命名对受限目录自动回退到 root 通道。
- **更多文件格式**：图片 40+（含 RAW / PSD / EXR / DDS / JP2）、视频（m2ts / vob / mxf / rm）、音频（ape / wv / dsf / midi）、电子书、磁盘映像、3D 模型、数据库、字幕、证书、更多编程语言（swift / dart / lua / php / vue / zig / proto …）。

---

## 26H2Beta2（versionCode 7）

- **Windows 11 风格“另存为”**：`SaveAsDialog` 复刻 Win11 保存对话框——标题栏、地址栏（上一级 / 刷新 / 当前路径）、左侧导航窗格（主页 / 下载 / 文档 / 图片 / 内部存储 / 根目录，宽屏 ≥620dp 显示）、文件列表（文件夹可下钻、点文件回填文件名）、底部“文件名 + 保存类型（按扩展名实时显示 *.ext）+ 编码”与保存 / 取消。窄屏自动收起导航窗格，和资源管理器本体同一套自适应规则。
- **编码自由选择**：新增 `TextCodec`，支持 UTF-8 / UTF-8 BOM / UTF-16 LE / UTF-16 BE / GB18030 / GBK / GB2312 / Big5 / Shift-JIS / EUC-JP / EUC-KR / ISO-8859-1 / Windows-1252 / Windows-1251 / KOI8-R / US-ASCII 共 16 种。打开时先看 BOM，再依次严格尝试 UTF-8 → GB18030 → Big5 → Shift-JIS → EUC-KR → Windows-1251，全部失败才退回 ISO-8859-1 并按原始字节保留（状态栏标记“有损”）。
- **编码切换两种语义**：点顶部编码按钮选新编码后，可“按新编码重新读取”（重新解码整份文件），或“只改变保存时的编码”（内容不动，落盘换编码），未保存改动不会被静默丢弃。
- **几乎所有文件可编辑**：双击非媒体文件直接进编辑器（Office 文档、配置文件、未知扩展名亦可）；视频 / 音频 / PDF 仍默认交给外部应用，但右键“打开方式”第一项永远是“文本编辑器”。二进制文件进入编辑器会在顶部提示“按字节显示，保存可能破坏原始结构”。
- **保存回退**：文件不可写时自动引导到“另存为”；Root 会话下写入 `/data`、`/system` 等受限路径改为临时文件 + su `cp` 落盘。

---

## 26H2Beta3（versionCode 8）

- **打开方式重做**：`ArchiveOps.isArchive` 不再用宽松的头部魔数启发式（它会误判普通文件），改为「扩展名白名单 + 仅限无扩展名文件的强签名（PK / 7z / Rar! / 1F8B / BZh / FD377A58）」。双击任意文件先按类型分派：目录 → 图片 → APK → 压缩包 → 视频/音频/PDF → 内置编辑器。
- **不适配提示**：视频 / 音频 / PDF 没有可用外部应用时，状态栏提示「该文件暂不适配，请耐心等待或使用其他方式打开」，不再静默失败或错误套用压缩包界面。
- **关于页署名**：关于对话框新增「作者 / 网名：mqpkol」。
- **桌面快捷方式修复**：快捷方式 Intent 同时写入 `explorer://open?path=...` data URI 与 extra（部分国产桌面会丢弃 extra），Manifest 注册 `explorer` scheme 的 VIEW 过滤器；`MainActivity` 在 `onCreate` / `onNewIntent` / `onResume` 三处解析路径（含“已有任务不触发 onNewIntent”的兜底），再把路径交给 `ExplorerState.pendingOpen`，由 `ExplorerApp` 组合完成后消费，避免被启动时的定位覆盖。新增 `isRequestPinShortcutSupported` 判定与旧桌面 `INSTALL_SHORTCUT` 权限。

---

## 26H2Beta4（versionCode 9）

- **“打开方式”漏应用修复**：原先只按精确 MIME 查询一次，扩展名未登记时直接退化成 `*/*`，于是注册了 `video/*`、`application/*` 的应用全被漏掉。现在 `mimeCandidates()` 依次探测「精确类型 → 大类通配 → text/plain → 任意类型」并合并结果，菜单上限从 10 个提到 40 个。
- **MIME 表补全**：mkv / webm / m2ts / vob / flac / opus / ape / epub / mobi / cbz / cbr / psd / heic / avif / jxl / tar / gz / bz2 / xz / zst / lz4 / jar 等补上正确类型；`MimeTypeMap` 返回 `application/octet-stream` 时按未知处理，不再误导查询。
- **启动回退**：`openWith` 与 `openExternally` 逐个候选 MIME 尝试，全部失败再退回“只带 data 不带 type”的绑定，避免列表里点了却打不开。

---

## 26H2Beta5（versionCode 10）

- **“打开方式”分层**：不再把所有响应该文件的应用一股脑列出来。`viewTargets` 给每个应用打上 `matchRank`：0 = 精确声明该 MIME，1 = 声明大类通配（如 `video` 通配），2 = 只声明任意类型。菜单先展示「可以打开此文件的应用」（rank 0/1），只有前两层全空时才退到「其他应用（未声明支持此格式）」并限量 8 个。
- 因此播放器、阅读器这类只注册大类通配的应用不会漏；同时文件管理器、网盘这类“什么都能收”的应用也不会再淹没真正支持该格式的选项。
- 「选择其他应用…」保持原样，走系统选择器兜住所有极端情况。

---

## 26H2Beta6（versionCode 11）

- **内置 WebView 网页预览**：`HtmlPreviewScreen` 自己持有 WebView（不是把文件丢给系统浏览器），工具栏含退出、重新加载、缩小 / 放大（textZoom 100→400 步进 25）、全屏；全屏时隐藏工具栏与系统栏，只留一个半透明“退出全屏”浮钮。支持双指缩放（`setSupportZoom` + `builtInZoomControls`，不显示系统缩放按钮）。
- **编码处理**：UTF-8 / UTF-8 BOM 页面按文件 URL 直接载入，相对路径的 css / js / 图片解析最稳；GBK、Big5 等先用 `TextCodec` 解码成 UTF-8 再 `loadDataWithBaseURL` 注入，基址仍是文件所在目录，不会乱码也不丢资源。Root 会话下受限目录的文件先拷到缓存再预览。
- **入口一（单文件）**：选中 html → 右键 → 打开方式 → “网页预览（WebView）”；同时 html 双击默认也进预览。
- **入口二（多文件）**：多选文件 → 右键 → 新增的“打开方式”子菜单 → “网页预览（N 个网页）”，进入后顶部是一排文件名标签，点标签切换；另有“文本编辑器（第 1 个文件）”“照片查看器（第 1 张）”和“选择其他应用…”。
- 支持 .html / .htm / .xhtml / .shtml / .mhtml / .mht。

---

## 26H2Beta7（versionCode 12）· APK 逆向 & 改包模块

对标 MT 管理器的逆向体验，界面与交互仍完全沿用本项目的 Windows 11 Fluent / 亚克力风格，只借鉴能力，不借鉴外观。

### 文件判定：后缀 + 文件头魔数双重校验
`RevProbe` 先读前 8 字节再决定类别，扩展名只作为辅助条件：

- **APK**：`PK\x03\x04` 且 zip 目录里同时存在 `AndroidManifest.xml` 与 `classes.dex`（`.apk/.apks/.xapk` 后缀直接放行）。
- **DEX**：`64 65 78 0A`（`dex\n`）+ 版本号（035/037/038/039…），并做头部 Adler32 校验；校验失败或类数异常少、字符串数异常多，直接判为加固。
- **resources.arsc**：`02 00` 且第 8 字节起的 packageCount > 0。
- **二进制 AXML**：`03 00`（RES_XML_TYPE）。
- **加固壳特征**：扫描 zip 条目名里的 `libjiagu`、`libprotectclass`、`libshell`、`libmobisec`、`libsecshell`、`libnesec`、`libbaiduprotect`、`ijiami`、`com.secneo.apkwrapper` 等 20 个标记，命中即判为加固，只显示“检测到加固保护”一条，不再展示任何反编译入口。
- **多选**：只要选中列表里有一个不支持或加固的文件，整个逆向菜单隐藏。

### 右键菜单入口（全部是二级菜单）
- APK → 「反编译查看」+「APK 改包工具」（解包资源 / Dex 编辑 / Arsc 编辑 / Manifest 编辑 / 重签名 / APK 优化对齐 / APK 共存 / 移除签名校验 / 重新打包 / 证书查看）
- 独立 DEX → 「Dex 编辑器++」/「DEX 信息分析」/「导出 smali」/「Dex 修复」/「字符串解密」/「混淆对抗」/「Dex 对比」
- resources.arsc → 「Arsc 编辑器」/「Arsc 编辑器++」/「翻译模式」/「资源查询」/「Arsc 对比」/「十六进制查看」
- 二进制 AXML → 「反编译 XML」/「权限 / 组件分析」/「资源 ID 转名称」/「十六进制查看」
- 图片、视频、文档、普通压缩包 → 完全不出现逆向相关菜单

### 已经能用的部分
- **Arsc 解析**：全局字符串池 → 包 → 类型 → 配置 → 条目全链路自解析，按语言配置分 chip 过滤，支持按名称 / 类型 / 值 / 资源 ID 搜索，底部显示条目总数与包名。解析失败给出“apktool 解包 → 十六进制”保底提示。
- **AXML 反编译**：字符串池 + 资源映射表重建标签树，可直接看到 `package / versionName / versionCode / minSdk`、权限清单、Activity/Service/Receiver/Provider 及 exported 状态；解析失败自动退到十六进制。
- **DEX 结构浏览**：header 校验、字符串池、类型表、proto 表、方法表、class_def 全解析，class_data 里的 `method_idx_diff` 按差值累加还原真实方法索引；界面按类展开方法，带访问标志（public/static/final/native/abstract…），支持类名/方法名搜索，1500 条上限防卡顿。
- **十六进制查看器**：2KB 分页、偏移跳转、hex + ASCII 双栏，按需 `RandomAccessFile` 读取，不整文件进内存。
- **对齐 / 重打包 / 去签名**：纯 Java 实现的 zipalign（STORED 条目用 `0xD935` extra 字段做 4 字节对齐）、目录递归 zip 回打包、剔除 `META-INF` 签名文件重写 zip。
- **重签名**：apksig 8.5.2，v1/v2/v3 独立开关，先对齐再签；内置测试证书（assets/testkey.p12，PKCS12，alias `explorer`）一键签，也支持填 keystore 路径 + 别名 + 两个密码走自定义私钥。输出 `xxx-signed.apk`，原包不动。
- **证书查看**：解析 `META-INF/*.RSA|DSA|EC` 取 subjectDN，并用 `ApkVerifier` 给出整体校验结果与 v1/v2/v3 存在性。

### 尚未内置（菜单里会明确说明，不假装可用）
- **Java 反编译引擎链**（jadx standard → simple → fallback → Vineflower → Procyon → CFR → JD-Core）：调度器按串行降级设计，但 jadx 等引擎体积数十 MB 且与 R8 混淆冲突，本版本未打包进 APK，`Dex 编辑器++` 当前提供类/方法结构浏览（smali 级保底视图）。需要真正的 Java 源码请在 Termux 用 jadx，或等后续“引擎外挂包”。
- **smali 反汇编 / 回编译**：依赖 baksmali/smali，同上未内置。
- **Arsc 写回、AXML 写回、APK 共存改包名**：需要二进制结构回写，当前以“解包 → 外部 apktool 修改 → 重新打包 → 重签名”流程兜底，界面文案已如实标注。
- **翻译模式**：当前是“按语言配置筛选 + 搜索”的汉化辅助视图，未接在线翻译接口。

### 安全与合规
> 仅允许对自己拥有、已获得授权的 APK 进行反编译与修改。修改他人应用可能违反法律、软件许可与服务条款。

所有改动类操作都写到新文件，不覆盖原包；每次签名 / 对齐 / 打包都有明确的状态反馈。

---

## 开源组件与协议

| 组件 | 版本 | 协议 | 用途 |
| --- | --- | --- | --- |
| AndroidX Core / Activity / Lifecycle | 1.13.x / 1.9.x / 2.8.x | Apache-2.0 | 基础框架 |
| Jetpack Compose（UI / Foundation / Material3） | 1.9.0 / 1.3.2 | Apache-2.0 | 全部界面 |
| Material Icons Extended | 1.7.8 | Apache-2.0 | 图标 |
| Kotlin Coroutines | 1.9.x | Apache-2.0 | 异步任务 |
| Haze | 1.6.10 | Apache-2.0 | API 31+ 真模糊（Mica / Acrylic 兜底） |
| Apache Commons Compress | 1.28.0 | Apache-2.0 | zip/tar 读写 |
| junrar | 7.5.5 | UnRAR License | RAR4 解压 |
| XZ for Java | 1.10 | Public Domain | xz 解压 |
| libarchive（zhanghai 绑定） | 1.1.7 | Apache-2.0（绑定）/ BSD-2-Clause（libarchive） | 7z / rar5 / tar.* / zst / lz4 等全格式 |
| desugar_jdk_libs | 2.1.5 | GPL-2.0 with Classpath Exception | Java 8+ API 兼容（minSdk 26） |
| Ackpine | 0.9.4 | Apache-2.0 | APK 安装会话 |
| apksig | 8.5.2 | Apache-2.0 | v1/v2/v3 签名与校验 |
| 图标素材 | — | CC0 / MIT（Iconify 各图标集） | `res/drawable-nodpi` 文件类型与文件夹图标 |

---

## 26H2Beta8（versionCode 13）· 逆向链路闭环与配套补齐

### 1. 外部工具桥（Termux RUN_COMMAND）
不把几十 MB 的反编译引擎塞进主包，改成“本地优先、外部补齐”：

- `ExtTools` 通过 Termux 的 `com.termux.RUN_COMMAND` 服务执行 bash 脚本，输出重定向到 `/sdcard/Android/media/com.explorer.apk/rev/log_*.txt`，主应用读取该目录不需要任何存储权限（Termux 需要「所有文件访问」）。
- 每次任务生成独立脚本 + 独立日志 + 独立退出码文件，`ExtConsoleScreen` 每 0.6 秒轮询日志并自动滚到底，支持复制日志、关闭控制台（进程继续跑）。
- 申请 `com.termux.permission.RUN_COMMAND` 权限，并在 `<queries>` 中声明 `com.termux` 以保证 Android 11+ 能查到包。
- 未安装 Termux 时不报错崩，弹出安装/配置指引（F-Droid 版本、`allow-external-apps=true`、所有文件访问）。

### 2. DEX 模块
- 新增「工具链」页面（`DexToolsScreen`），把每条能力的状态写清楚，不再藏菜单：
  - **Java 反编译（Termux · jadx）**：一键执行 `jadx --no-res -d <out> <dex>`，输出目录在共享存储，反编译完可直接在应用里浏览 `.java`。
  - **内置引擎（jadx / Vineflower / Procyon / CFR / JD-Core）**：明确标注「未打包」并给出原因（体积、R8、构建内存），同时说明插件包方案（独立 APK + ContentProvider，未安装时入口标注「需插件」）。
  - **导出 smali**：`baksmali d`。
  - **Dex 修复**：`baksmali d` → `smali a` 往返，输出 `xxx_fixed.dex`，原文件不动。
  - **字符串解密 / 混淆对抗**：给出可执行的完整步骤与替代命令（`jadx --deobf`），不假装一键。
  - **Dex 对比**：本地实现，见下。
- **本地 Dex 对比**（`DexDiff`）：按类名与方法签名做集合差，输出新增类、删除类、方法数变化与方法级增删，纯内存计算，不依赖任何外部引擎。

### 3. APK 改包全链路
新增「改包全链路」面板：解包（apktool d / 本地 zip）→ 编辑（直接跳进解包目录）→ 打包（apktool b / 本地 zip）→ 对齐（本地 zipalign）→ 签名（本地 apksig），每一步显示已完成/未执行，外部步骤带实时日志。

### 4. ARSC / AXML 写回策略（明确两条路线）
- **本地**：只读预览 + 搜索 + 按语言筛选（快、零风险）。
- **写回**：`导出可回编 XML` 把条目按类型导出成 `values.xml`，覆盖 apktool 解包目录里的 `res/values/strings.xml` 后 `apktool b` 回打包。原因写在界面上：arsc 字符串池 UTF-8/UTF-16 混排，长度变化会牵连全部 offset，本地写回极易产出畸形资源表。
- **AXML**：本地反编译已可用，新增 `导出 XML`（写 `.decompiled.xml`），修改后同样交给 apktool 回编译。

### 5. 多选自动分类（不再一刀切隐藏）
多选时把文件分成两类：支持逆向的给「批量查看」「批量 Dex 对比」「资源表并列查看」「证书查看」；加固/不支持的单独一条「N 个文件不支持逆向（查看原因）」，点开按文件列出判定依据与命中的壳文件。单个加固文件改为打开「加固检测报告」页，逐条列出 Adler32 校验失败、class_defs 异常、命中 `libjiagu` 等具体特征，并解释为什么静态反编译看不到业务代码。

### 6. 配套小功能
- **点九图**：`.9.png` 自动识别，解析 `npTc` 块的四条切分线与 padding，预览时可用工具栏开关叠加参考线（青色 = 拉伸区，琥珀 = padding，红框 = 内容区），标题下显示“点九 N×M 拉伸区”。
- **缩略图**：列表里图片与视频直接出缩略图（图片 BitmapFactory 降采样，视频 MediaMetadataRetriever 抓帧），24MB LruCache，失败自动退回类型图标；APK 仍读应用自带图标，未知二进制走文档兜底图标。
- **十六进制查看器增强**：文本/十六进制双向搜索（1MB 分块，不整文件进内存）、按偏移跳转、首页/末页、2KB↔8KB 分页切换、复制本页。
- **批量查看**：多选合法 arsc/dex/axml 后进入标签页批量查看器，标签横向切换。

---

## 26H2 Beta9（versionCode 14）

Beta8 的 ExtTools/Termux 链路、DEX 本地优先策略、ARSC/AXML 只读预览、五步改包面板、多选分类、点九图与缩略图全部原样保留，本版在其上做增量。

### 1. 文件夹 ↔ 文件互转
- **文件夹转为文件**（仅文件夹出现）：空文件夹走轻确认 + 可自定义后缀；非空文件夹弹红色高风险二次确认，三个出口——打包为 ZIP / 清空后转为空文件 / 取消。
- **空文件转为空文件夹**（仅 0 字节文件出现）：删除文件、同位置建同名目录（去掉扩展名）。
- **安全**：删除前把内容打包到 `cache/undo/`；每次转换入撤销栈（最多 20 条），工具栏「更多」菜单里的「撤销：…」可回滚（栈空时显示为“撤销上一步转换”并置灰）；任何删除都经过弹窗，没有静默删除。
- 撤销逻辑：ZIP 模式删 zip、解包恢复目录；清空模式删文件、解包备份恢复；空文件夹模式删文件、重建目录；空文件模式删目录、重建 0 字节文件。

### 2. 逆向菜单规范化
- 每个逆向项右侧标注来源：**本地** / **Termux** / **apktool** / **本地导出** / **外部**。
- 顺序固定为三段：`内置预览 / 批量工具` → `导出工程 / 资源导出` → `外部工具`。
- **导出完整反编译工程**（APK）：调用 `apktool d` 输出到同级 `xxx_project/`，页面实时显示日志，完成后给出「打开工程文件夹」与「进入改包面板」；改包面板第 3 步自动识别 `apktool.yml` 并指向该工程。加固包、空文件、apktool 缺失、解包失败都给出明确原因，不崩溃。
- **使用 MT 管理器打开编辑**：检测 `bin.mt.plus`（含 canary/beta），未安装则整条菜单不出现；点击通过 FileProvider + ACTION_VIEW 定向唤起，文案注明“编辑逻辑由 MT 提供，本程序仅唤起”。

### 3. 关于内置反编译引擎（评估结论）
本版不内置 jadx。评估数据：`jadx-core 1.5.1` 核心 jar 仅 2.1MB，但完整运行需要 smali、guava、jcommander 等依赖，实际增量约 12–18MB；且 jadx 大量使用 `java.nio.file`、`java.util.stream` 等 Java 11 API，需要 desugar 与 R8 keep 规则配合，风险集中在运行时而非体积（100MB 上限并不构成阻碍）。当前环境没有真机/模拟器可验证，强行内置等于把未验证的引擎塞进稳定版主包。因此维持“本地结构浏览 + Termux jadx”方案，插件包（`com.explorer.apk.engine` + ContentProvider）接口已预留，等有可验证设备再落地。

### 4. 编辑链路兜底顺序（与实现一致）
1. 本地预览 + 批量查看（Dex 类树、Arsc 检索、Axml 反编译、十六进制）；
2. 导出完整反编译工程 → 在本管理器编辑 → 五步面板重新打包；
3. 唤起 MT 管理器原地编辑（已安装时）；
4. 全链路失败：显示错误原因，原文件一律不动。

> Beta9 修订记录：后台空白处菜单代码（`buildBackgroundMenu`）在 Beta8 起就没有接线（仅 `showMoreMenu` 生效），早期文档写成“空白处右键撤销”属于描述错误，现已把撤销入口并入工具栏「更多」菜单，并同步修正转换提示文案。

### 5. 明确的“不做”
- 不实现 ARSC/AXML 二进制原地写回：字符串池与 offset 连锁，写回极易产出畸形资源表。修改一律走“导出 XML/工程 → 编辑 → apktool 打包”。
- APR 共存仍只做复制改名，改包名需 apktool 解包后修改。
- Termux 相关能力必须装 Termux 并开启 `allow-external-apps`；apktool 相关必须 `pkg install apktool`。界面对此逐项标注，不做可点但无效的假按钮。

### 6. 依赖与协议
本版未新增第三方运行时依赖（仅使用既有 Compose、Haze、commons-compress、junrar、XZ、libarchive、desugar、Ackpine、apksig）。外部工具 jadx（Apache-2.0）、apktool（Apache-2.0）、baksmali/smali（BSD-3-Clause）由用户在 Termux 自行安装，不随 APK 分发。

> 免责声明：仅允许对自己拥有、已获得授权的 APK 进行反编译与修改；不得用于破解他人付费应用或绕过安全机制。

## 26H2 Beta10（versionCode 15）：内置 PTY 终端

### 这是什么
不是“命令执行窗口”，是挂在真实 PTY 上的 shell：`openpty → fork → setsid → TIOCSCTTY`，子进程拿到 `/dev/pts/N` 作为控制终端，所以 `tty`、`isatty`、行编辑、`Ctrl+C` 发 SIGINT、`TIOCGWINSZ` 取窗口大小这些行为与系统终端一致。

### 实现分层
| 层 | 文件 | 职责 |
| --- | --- | --- |
| 原生 | `app/src/main/cpp/pty_bridge.c` | 分配 ptmx/pts、fork+exec `/system/bin/sh`、read/write、`TIOCSWINSZ`、waitpid、kill |
| 会话 | `core/term/TermSession.kt` | 读线程收字节 → 主线程每 16ms 合批 → 界面；保留最近 512KB 供界面重建回放；退出码回调 |
| 渲染 | `assets/term/`（xterm.js 4.19 + fit addon） | 转义序列、256 色、光标、滚动、选中复制 |
| 界面 | `ui/TerminalScreen.kt` | 工具栏（字号/粘贴/复制/清屏/重启/关闭）、快捷键盘（Esc/Tab/Ctrl+C/D/L/Z/方向/Home/End/`|`/`/`/`-`/`~`） |

### 入口
- 工具栏「更多」→「打开终端（当前目录）」
- 文件夹右键 →「在终端中打开」；文件右键 →「在终端中打开所在文件夹」

### 环境
`HOME=/data/data/com.explorer.apk/files/home`（自动创建 `bin/` 并置于 PATH 首位），`TERM=xterm-256color`，`PATH` 含 `/system/bin`、`/system/xbin`、`/product/bin`、`/system_ext/bin`、`/odm/bin`。

### 硬性限制（如实标注，不糊弄）
- **不能借用 Termux 的二进制**：Termux 的家目录是它自己的 uid 0700，别的应用 exec 会被 SELinux/权限拒绝——这正是外部工具走 `RUN_COMMAND` 而不是直接调用的原因。所以内置环境里没有 curl / git / python / apktool，只有系统自带的 toybox 命令集。
- **无 root**：`/data` 下其他应用目录、`/system` 写入都不可用；`pm`、`am`、`dumpsys` 受 shell 权限约束，`pm install` 之类需要系统权限的会失败。
- **进程随应用退出而终止**：没有常驻守护，切走再回来会话仍在（内存态），但进程被系统回收就结束。
- **依赖系统 WebView**：渲染层是 xterm.js，Android 9 自带 WebView 可跑；ROM 移除 WebView 的设备上终端页会是空白，目前没有做降级渲染。
- 子进程的作业控制（`fg`/`bg`/`jobs`）依赖 mksh 自身实现，能用但不是完整 bash。

### 许可
xterm.js 与 xterm-addon-fit 均为 MIT，随 APK 打包；未引入 Termux（GPLv3）任何代码。原生桥为本项目自写（MIT）。

### 26H2 Beta10.1（versionCode 16）：终端的另外两个入口

1. **地址栏输入 `linux` 回车**：地址栏右侧新增铅笔按钮（编辑地址），点开后地址变成可编辑输入框；清空后输入 `linux`（或 `term` / `shell`）回车，直接在当前目录打开终端。也支持 `linux /sdcard/Download` 这种带路径的写法；输入普通路径则照旧跳转，不存在时提示「路径不存在」。
2. **Shift + 右键**：文件 / 文件夹上按住 Shift 点右键，弹出专用菜单——「在 Linux 中打开」（目标为该文件夹，文件则取所在目录）、「复制路径」、「在文件管理器中打开」。空白处 Shift + 右键同样生效，目标为当前目录。
3. **触屏兜底**：没有物理 Shift 的设备（手机）在列表空白处长按，弹出同一个 Linux 菜单，避免这两个入口只在鼠标+键盘下可用。

### 26H2 Beta10.2（versionCode 17）：多选重做 + 剪切残留修复

**鼠标框选**
- 左键在文件区按住约 350ms 不动，进入框选态：拖动出现半透明蓝色选框，松开按“矩形与行区域相交”判定选中，并替换当前选择集。
- 仅对鼠标指针（`PointerType.Mouse`）生效，触屏拖动仍然是滚动列表，不会误触。
- 行位置来自每行 `onGloballyPositioned` 登记的 `boundsInRoot()`，行被回收/滚出时会注销，避免选中屏幕外已销毁的行。
- 长按后没有产生位移（<4px）不会改动现有选择，避免“只是按住看了一眼”就把选择清空。

**触屏多选**
- 长按文件 → 右键菜单新增「多选」→ 进入多选模式：顶部出现“多选：点按选择，已选 N 项”，此时单击条目为勾选/取消，不再打开文件；条上有「全选」「完成」。
- 再长按同一个文件，菜单项变为「退出多选」；返回键第一优先退出多选模式。
- 选中后直接用命令栏的剪切 / 复制 / 删除 / 共享，行为与单文件一致。

**剪切残留 bug**
- 原因：`paste()` 只 `reload()` 当前（目标）标签，源目录所在的其它标签保留旧 `entries`；切回标签时 `selectTab()` 只切 `activeTabId`，不重读磁盘。
- 修复两处：`paste()` 记录被剪切项的父目录，移动完成后把所有停在源目录的标签一起 `reload`；`selectTab()` 切换后强制重读一次磁盘。现在剪切到别处，切回原目录立即是新列表，不需要手动刷新。

### 26H2 Beta10.3（versionCode 18）：管理已安装应用

工具栏「更多」→「管理已安装应用」（标注「本地」）。数据全部来自 `PackageManager`，不联网、不申请额外权限（复用已有的 `QUERY_ALL_PACKAGES` 与「所有文件访问权限」）。

**分组与列表**
- 打开后自动按 `ApplicationInfo.FLAG_SYSTEM` / `FLAG_UPDATED_SYSTEM_APP` 分成「用户应用」和「系统应用」两组，各自带数量，用顶部两个胶囊切换，默认停在用户应用。
- 每行显示应用图标、名称、包名、版本名与安装大小；已停用的应用名称置灰并标「已停用」。
- 右上角搜索框按名称或包名过滤，刷新按钮重新读取列表（安装/卸载后不必重进页面）。
- 图标按包名懒加载，滚动时才取，不阻塞列表。

**详情面板**
- 点任意一条打开详情：宽屏（≥720dp，平板/横屏）为左右分栏，左侧列表、右侧详情；窄屏为整页详情，返回键先回列表再关闭面板。
- 「应用信息」：版本名称、版本号、分类（用户应用 / 系统应用 / 系统应用（已更新））、启用状态、安装大小、安装时间、更新时间。
- 「技术信息」：最低 SDK、目标 SDK、UID、分片 APK 数量、数据目录、APK 路径、签名 SHA-256（逐字节以 `:` 分隔，可长按选择复制）。
- 面板右上角为「提取 APK」与「复制包名」两个按钮。

**提取 APK**
- 目标固定为公共 `Download` 目录，文件名 `<应用名>_<版本名>.apk`，非法字符替换为 `_`；重名自动加 ` (1)`、` (2)`，不覆盖已有文件。
- 带分片的安装包（App Bundle 装出来的应用）会建同名文件夹，放入 `base.apk` 与各 `config.*` 分片，便于整套重装；单个 APK 的应用直接落一个文件。
- 提取过程显示进度条与当前文件名，完成后提示完整路径，并提供「在文件管理器中打开」直接跳到该目录。
- 逐块（256KB）复制，写完校验目标长度与源一致；失败会删掉半成品并给出原因。

**边界**
- 只读不写：不提供卸载、停用、清除数据、强制停止，避免误操作破坏他人应用；本页面所有操作都不修改已安装的应用。
- 前置条件：写公共 `Download` 需要「所有文件访问权限」（`MANAGE_EXTERNAL_STORAGE`），未授权时提示检查权限，不做静默降级。
- 个别厂商把 APK 放在不可读的分区，这类应用会在详情里显示「读不到源 APK：<路径>」，列表与详情仍可正常查看。
- 加固包照样能提取，但提取出的 APK 与设备上一致，是否能反编译取决于该壳本身。

### 26H2 Beta10.4（versionCode 19）：给别的应用当文件选择器 + 终端组件

**一、外部选文件（ACTION_GET_CONTENT / ACTION_OPEN_DOCUMENT）**

别的应用点「打开文件 / 选择文件」时，系统选择器里现在会出现 File Explorer；选中后进入一个专用界面，不加载标签页、不挂逆向菜单，也不会改动用户原本的浏览状态。

- 单/多选：按对方是否带 `EXTRA_ALLOW_MULTIPLE` 决定，单选点一下即选中，多选可连续点、底部显示已选数量。
- 类型过滤：读 `intent.type` 与 `EXTRA_MIME_TYPES`，只列出匹配的文件（文件夹始终可见），标题栏写明「仅显示 image/*」这类提示。
- 顶部：关闭、路径栏、上一级、显示隐藏文件、刷新；下面是「内部存储 / 下载 / 图片 / 相机 / 文档 / 音频 / 视频」快捷位置。
- 底部：当前选择名（或「已选 N 个文件」）、取消、选择。没有存储权限时页内出现「去授权」，不静默变成空列表。
- 回传：用已有的 FileProvider 生成 `content://`，单选取 `setData`，多选同时塞 `ClipData` 与 `EXTRA_STREAM`，并带 `FLAG_GRANT_READ_URI_PERMISSION`；能拿到调用方包名时再 `grantUriPermission` 精确授权一次。
- 实现边界（如实标注）：
  - 只接 GET_CONTENT 与 OPEN_DOCUMENT。`OPEN_DOCUMENT_TREE` 需要真正的 DocumentsProvider，本应用没有实现，所以清单里没有注册它——不会出现"选了却没反应"的情况。
  - 不是 DocumentsProvider，因此对方调用 `takePersistableUriPermission` 会失败，授权只在本进程/本次任务内有效（URI 本身可读，但重启后不再持久）。
  - 不是保存对话框：`ACTION_CREATE_DOCUMENT` 未处理。
  - 返回的是原文件地址，不复制、不转码；文件大小与对方读取速度取决于原始存储。

**二、终端组件（终端工具栏「组件」）**

内置终端原来只有系统 toybox 命令，现在有两条补工具的路线，并且把限制写在面板里。

1. **经 Termux 安装**：Python 3、Node.js、OpenJDK 17、Git、curl、jq、jadx、apktool、OpenSSH、Vim，每项一个「安装」按钮，实际执行 `pkg install -y <包名>` 并回显版本号，日志进已有的外部控制台（`/sdcard/Android/media/com.explorer.apk/rev/`）。需要 Termux 已开启 `allow-external-apps`、授予「所有文件访问」并授予 RUN_COMMAND 权限；未安装 Termux 时按钮置灰，只留「获取 Termux」。
2. **装到本机终端目录**：填直链 + 组件名 → 下载（跟随最多 5 次重定向、按 Content-Length 显示进度、64KB 分块）→ 用 libarchive 判断并解压到 `files/home/opt/<名称>`（解压出来只有一层同名目录时自动压平）→ 给 bin 下的文件加可执行位 → 记录来源 URL。也支持直链是单个可执行文件的情况，落到 `opt/<名称>/bin/<名称>`。
3. **PATH**：`$HOME/bin` → `$HOME/opt/*/bin` → `/system/bin` …，另导出 `OPT` 变量。安装或删除后需要重开终端（`exit` 再进）才生效。
4. **自检**：对本机安装的组件依次尝试 ① 直接执行 ② `/system/bin/linker64` 引导执行，成功则显示第一行版本信息；都失败时明确写出原因——Android 10 起禁止应用 `execve` 自身数据目录中的文件（W^X），未 root 无法绕过，请改用 Termux 路线。这条限制决定了"把 Python 塞进 APK 自己的目录"在本项目里不做承诺。
5. 面板里可以删除已装组件；所有下载/解压日志就地滚动显示，不写死成功状态。

### 26H2 Beta10.5（versionCode 20）：选择器长按多选 + 文件夹可选

**长按进入多选**
- 在选择器里长按任意一行（文件或文件夹），进入多选模式：此时单击为勾选 / 取消，被选行显示勾选标记与选中底色，底栏实时显示「已选 N 项（含 M 个文件夹）」。
- 底栏出现「退出多选」，退出时清空选择；没有长按过、且调用方本来就允许多选时，单击照旧是勾选，不需要先长按。
- 调用方只允许单选（没带 `EXTRA_ALLOW_MULTIPLE`）时，长按会提示「对方应用只允许选择一个文件」并保持单选，不会悄悄返回多个地址。
- 选择可以跨目录累积：进子目录、返回上级都不丢已选项（只剔除已不存在的路径），底栏会一直显示数量。

**文件夹选中**
- 只有在调用方声明接受目录时才可勾选文件夹：判定依据是 `type` / `EXTRA_MIME_TYPES` 中出现 `vnd.android.document/directory`（DocumentsContract 的目录 MIME），也兼容部分文件管理器用的 `resource/folder`、`inode/directory`。
- 对方没声明时，文件夹仍可点进去浏览，只是长按提示「对方应用未声明支持文件夹，只能选文件」，不给出不会生效的选择。
- 只选文件夹时回传结果的 `type` 设为 `vnd.android.document/directory`；文件与文件夹混选时为 `*/*`，并同时带 `ClipData` 与 `EXTRA_STREAM`。

**仍然不做的**
- `ACTION_OPEN_DOCUMENT_TREE` 依旧没有注册。需要 tree URI 的场景（例如 Chromium 的「上传文件夹」）本质上要求一个 DocumentsProvider，本应用没有实现；返回一个非 provider 的 `content://` 会让对方在 `DocumentsContract` 查询时失败，所以宁可不接。
- 因此"网页允许上传文件夹"这一类请求，目前仍需系统文件选择器；本应用的选择器覆盖的是普通文件选择，以及声明了目录 MIME 的调用方。

### 26H2 Beta10.6（versionCode 21）：版本号改成运行时读取

「关于」与「设置」页脚原来写死为 `26H2Beta6`，之后每次迭代都没同步。现在两处都从 PackageManager 读：关于页显示「版本 <versionName>（versionCode N）」，设置页脚显示 `File Explorer <versionName> · 冬季 · Android 8.0+ · Fluent Design / Mica`，以后改版本号只需改 `build.gradle.kts`，界面不会再有滞后的硬编码。

### 26H2 Beta10.7（versionCode 22）：内置 MCP 服务器

入口：工具栏「更多」→「MCP 服务器」。进入后先显示加载态（生成令牌 → 绑定端口 → 读取网络地址），加载完成才列出地址。

**两个地址，按需选择**
1. **本机回环** `http://127.0.0.1:<port>/mcp`：只绑 loopback，仅本设备可连；桌面端可用 `adb forward tcp:<port> tcp:<port>` 接进来。
2. **局域网** `http://<设备IPv4>:<port>/mcp`：需要点选后才把监听切到 `0.0.0.0`，同 Wi-Fi 的客户端可直接连；取不到局域网 IPv4（没连 Wi-Fi / 只有 IPv6）时卡片置灰并写明原因。

端口从 8765 起自动找空位，最多试到 8776；卡片显示真实地址，改端口后以页面为准。

**协议**
- JSON-RPC 2.0 over HTTP：`POST /mcp`，响应 `application/json`；`GET /` 与 `GET /health` 返回运行状态。
- 实现 `initialize`（protocolVersion 2025-06-18，capabilities.tools）、`notifications/*`（202 Accepted）、`ping`、`tools/list`、`tools/call`；其余方法返回 -32601。
- 没有实现 SSE 流式通道（`GET /mcp` 返回 405），也没有 resources / prompts / sampling，只做工具。

**工具**
`fs_list`、`fs_stat`、`fs_read_text`、`fs_read_base64`、`fs_write_text`、`fs_mkdir`、`fs_move`、`fs_delete`、`fs_search`、`device_info`。

**安全**
- 每次启动生成 24 位令牌，请求需带 `Authorization: Bearer <令牌>`（也接受 `X-MCP-Token`），错误返回 401。
- 写入类工具（write / mkdir / move / delete）默认关闭，需在页面打开「允许写入文件」；关闭时明确返回拒绝原因，不是静默失败。
- 监听局域网默认关闭，必须手动切换；令牌随进程重启更换。

**限制**
- 服务跑在本应用进程里，进程被回收即停止，没有前台服务或常驻守护。
- 新版 Android 对本地网络访问可能另有系统级限制，连不上时改用回环 + `adb forward`。
- 没有鉴权以外的访问控制：拿到令牌的人在监听期间可读写你授权的目录，别在不可信网络上开局域网监听。

---

## 26H2Beta10.8（versionCode 23）

这一版把「用电脑操作手机上的文件」做进了应用里：一条是 USB + adb，一条是 Shizuku。

### Shizuku 激活

设置 → 外部控制 → Shizuku。装好 Shizuku 并激活一次后点「请求授权」，授予本应用后即可用 shell（uid 2000）身份访问普通权限读不到的位置，例如 `/sdcard/Android/data`、`/sdcard/Android/obb`、`/data/local/tmp`。

实现走 Shizuku 13 官方的「用户服务」机制：AIDL 声明 `com.explorer.apk.shizuku.IUserService`，Shizuku 以 shell 身份拉起 `ExplorerUserService` 进程，命令由该进程 fork 子进程执行，返回 stdout+stderr。目录列表用 `find ... -exec stat -c '%n|%s|%Y|%F'` 解析；文件读取用 `head -c` 限长。

需要说明的边界：shell 身份不等于 root，`/data/data` 下其它应用的数据仍然读不到；Shizuku 服务端用固定 transaction 码 16777115 通知用户服务退出，该值超出 AIDL 允许的 id 上限（16777114），所以在 `onTransact` 里手工拦这个码。

`FileRepository.listDirectory` 在 root 不可用时会退回 Shizuku 列表，两条路径（目录不存在、`listFiles()` 返回 null）都覆盖。

### ADB 模式

设置 → 外部控制 → ADB 模式。前提是数据线连着电脑、手机开发者选项打开 USB 调试、电脑装了 platform-tools。页面给出两条通道：

**通道 A · MCP over adb forward**
用 `adb forward tcp:PORT tcp:PORT` 把手机回环端口映射到电脑，再用任意 MCP 客户端连 `http://127.0.0.1:PORT/mcp`，复用「更多 → MCP 服务器」里的 10 个工具。页面能一键启动回环 MCP、复制 forward 命令、跳回 MCP 页。

**通道 B · am broadcast 命令**
```
adb shell am broadcast -a com.explorer.apk.ADB_COMMAND -n com.explorer.apk/.AdbCommandReceiver \
  --es token <令牌> --es cmd ls --es path /sdcard
adb shell cat /sdcard/Android/media/com.explorer.apk/adb/last-result.txt
```
因为广播只能同步回一个「已接收」，真正的输出写到 `/sdcard/Android/media/com.explorer.apk/adb/last-result.txt`（外部存储不可写时退到应用私有目录），附执行耗时，另有 `commands.log` 追加保留最近记录供排查。

支持命令：`ping`、`info`、`ls`、`stat`、`read`、`write`、`mkdir`、`rm`、`mv`、`cp`、`open`。对应参数 `--es path`、`--es path2`、`--es text`、`--ei maxBytes`、`--ez recursive`。

安全：receiver 是导出的，任何应用都能发广播，所以每次都要校验令牌（20 位，存在应用私有 SharedPreferences，可一键更换，旧令牌立即失效）；破坏性命令（write / mkdir / rm / mv / cp）默认关闭，需要手动打开「允许破坏性命令」，只读命令不受影响。

### 其他

- 版本号升到 26H2Beta10.8 / versionCode 23，「关于」页显示的值来自 `PackageManager`，不再有硬编码残留。
- 新增依赖：`dev.rikka.shizuku:api:13.1.5`、`dev.rikka.shizuku:provider:13.1.5`；开启 `aidl = true`。
- 清单新增 `moe.shizuku.manager.permission.API_V23`、`rikka.shizuku.ShizukuProvider`（authorities `${applicationId}.shizuku`）、`.shizuku.ExplorerUserService`、`.AdbCommandReceiver`。

### 验证范围

APK 6.87 MB，签名证书 SHA-256 与之前版本一致（`0a0668…9063`），可覆盖安装；`aapt2` 核验 versionCode 23 / versionName 26H2Beta10.8 / minSdk 26 / targetSdk 36；`apksigner verify` 通过。dex 字符串核对已确认 ADB 模式、两条通道、命令表、Shizuku 授权文案全部打进包内。

没有真机与 Shizuku 环境，Shizuku 用户服务的实际绑定、shell 身份下的目录读取，以及广播命令的端到端流程只完成编译级验证，需要在设备上确认。
