# File Explorer 26H2 「冬季」

Android 上的 Windows 11 文件资源管理器复刻：Fluent / Mica 界面、多标签、libarchive 全格式压缩、APK 逆向与改包、内置 PTY 终端，外加 MCP、Shizuku、ADB 三条外部控制通道。开源、免费、无账号、无 VIP。

- 当前版本：**26H2Beta10.8**（versionCode 23）
- 包名：`com.explorer.apk`
- 最低系统：Android 8.0（minSdk 26）／targetSdk 36／compileSdk 37
- 架构：arm64-v8a、armeabi-v7a
- 安装包：6.87 MB
- 技术栈：Jetpack Compose + compose-fluent-ui（Fluent 2 控件层与 Mica/Acrylic 材质）+ Haze（Android 12+ 真模糊，低版本透底降级）+ libarchive（NDK）+ apksig

## 现在能做什么

### 文件管理

- 多标签页，每个标签独立路径、历史与选择；地址栏面包屑、前进 / 后退 / 向上、刷新。
- 导航窗格（主页 / 快速访问 / 此电脑 / 磁盘容量条），宽屏常驻、窄屏抽屉；232 / 250 / 280dp 三档。
- 详细信息 / 大图标 / 列表三种视图，列头排序，图片与视频出缩略图（24MB LruCache）。
- 右键菜单（触屏长按 / 鼠标右键）与 Windows 同结构，文件与空白两套；「打开方式」列出全部已注册应用及真实图标。
- 新建文件夹、文本文档、Word / PowerPoint / Excel（真实 OOXML）、ZIP；重命名、批量重命名（查找替换 / 前后缀 / 序号）。
- 属性面板（递归目录大小、权限、时间、MD5 / SHA-256）；隐藏文件开关；收藏夹与最近访问。
- 文本 / 代码编辑器：Python、C、C++、C#、Java、Kotlin 语法高亮，17 种编码，Windows 11 风格另存为。
- 图片查看器：JPEG / PNG / WebP / GIF / BMP / ICO / HEIF / AVIF 等内置打开，缩放、旋转、EXIF 校正。
- 压缩与解压：ZIP、7Z、RAR（含 RAR5）、TAR、GZ、BZ2、XZ、LZ4、ZSTD、CAB、ISO、LZH、CPIO、XAR，浏览包内、单条提取、解压全部、按 12 种格式压缩。
- APK 安装走 Ackpine 的 PackageInstaller 会话，失败回退系统安装广播。

### APK 逆向与改包

- **判定**：`RevProbe` 后缀 + 文件头魔数双重校验（APK 需 zip 内同时有 `AndroidManifest.xml` 与 `classes.dex`；DEX 校验 `dex\n` 与头部 Adler32；arsc 校验 `02 00` 与 packageCount；AXML 校验 `03 00`）。
- **加固识别**：扫描 20 个壳特征（`libjiagu`、`libprotectclass`、`libshell`、`libmobisec`、`libsecshell`、`libnesec`、`libbaiduprotect`、`ijiami`、`com.secneo.apkwrapper` 等），命中后打开独立检测报告，列出 Adler32 结果、类数量、命中的具体壳文件，说明为什么静态反编译看不到业务代码。
- **本地解析**：arsc（字符串池 → 包 → 类型 → 配置 → 条目，语言筛选、四维搜索）、AXML（标签树 + 权限 / 组件 / exported 状态）、DEX（header、字符串池、类型表、proto、方法表、class_def，smali 级类方法树）、十六进制（双搜索、偏移跳转、2KB↔8KB 分页、大文件按需读取）。
- **本地工具**：zipalign（STORED 条目 `0xD935` extra 字段对齐）、目录回打包、去签名重写 zip、apksig v1/v2/v3 签名、证书链与 `ApkVerifier` 校验、纯内存 DEX 对比（类名 + 方法签名集合差）。
- **五步改包面板**：解包 → 目录编辑 → 打包 → 对齐 → 签名，每步显示状态，外部步骤带实时日志。
- **导出完整反编译工程**：`apktool d` 输出到同级 `xxx_project/`，完成后可直接「打开工程文件夹」在本管理器里改，再回五步面板打包。
- **多选分类**：不再一刀切隐藏菜单。支持逆向的文件单独给「批量查看 / 批量 Dex 对比 / 资源表并列 / 证书查看」入口，加固或不支持的单独一条「N 个文件不支持逆向（查看原因）」。
- **可选唤起 MT 管理器**：检测到 `bin.mt.plus` 才出现，FileProvider 传路径，文案注明编辑逻辑由 MT 提供。
- 每个逆向项右侧标注来源：本地、Termux、apktool、本地导出、外部。

### 内置终端

- 原生层建立真实伪终端（ptmx/pts + fork + setsid + TIOCSCTTY），不是管道模拟，`tty`、`Ctrl+C`、窗口尺寸、前后台任务都正常。
- 三个入口：工具栏「更多 → 打开终端」、清空地址栏输入 `linux` 回车、Shift + 右键「在 Linux 中打开」——后两者直接在该目录起终端。
- 组件面板：Termux 路线 `pkg install -y` 装 python / nodejs / openjdk-17 / git / curl / jq / jadx / apktool / openssh / vim；本机路线直链下载解压到 `files/home/opt`，并如实报告 Android 10+ 的 W^X 限制。
- PATH 自动包含 `$HOME/bin` 与 `$HOME/opt/*/bin`，导出 `OPT`。

### 外部控制

- **MCP 服务器**：纯 JDK 实现，JSON-RPC 2.0 over HTTP，`POST /mcp`，实现 `initialize`（2025-06-18）、`ping`、`tools/list`、`tools/call`；10 个工具（fs_list / fs_stat / fs_read_text / fs_read_base64 / fs_write_text / fs_mkdir / fs_move / fs_delete / fs_search / device_info）；端口 8765–8776 自动找空位；24 位 Bearer 令牌；写工具默认关；默认只绑 127.0.0.1。
- **Shizuku**：走官方用户服务机制（AIDL `IUserService` + `ExplorerUserService`），授权后以 shell（uid 2000）身份读 `/sdcard/Android/data`、`/Android/obb`、`/data/local/tmp`；普通权限读不到的目录自动回退到这条路。
- **ADB 模式**：USB 连电脑后用官方 adb 操作本应用。通道 A 是 `adb forward` + 回环 MCP；通道 B 是 `am broadcast` 命令（ping / info / ls / stat / read / write / mkdir / rm / mv / cp / open），结果写到 `/sdcard/Android/media/com.explorer.apk/adb/last-result.txt`，另附 `commands.log`。广播必须带 20 位令牌，写类命令默认关。

### 给别人当文件选择器

- 注册 `GET_CONTENT` 与 `OPEN_DOCUMENT`，别的应用或网页选文件时可直接选「File Explorer」，进入独立的专用选择界面（路径栏、快捷位置、按 MIME 过滤、显示隐藏、去授权）。
- 长按任意行进入多选，可跨目录累积；单选取方长按会提示「对方应用只允许选择一个文件」。
- 文件夹可选：只有对方声明了目录类型（`vnd.android.document/directory` 等）才允许，混选时结果类型为 `*/*`。

### 应用管理

- 「更多 → 管理已安装应用」：自动分用户应用 / 系统应用，搜索、刷新；宽屏左右分栏、窄屏整页详情。
- 详情含版本、分类、状态、大小、时间、minSdk / targetSdk、UID、分片数、数据目录、APK 路径、签名 SHA-256。
- 右侧「提取 APK」写到 `Download/<名>_<版本>.apk`；分片包建同名目录放 base.apk 与各 config 分片，256KB 分块复制并校验长度，失败删半成品。

### 文件夹 ↔ 文件互转

- 选中文件夹出现「文件夹转为文件」：空文件夹轻确认 + 自定义后缀；非空文件夹红色二次确认，三个出口——打包为 ZIP / 清空后转为空文件 / 取消。
- 选中 0 字节文件出现「空文件转为空文件夹」。
- 执行前把内容打包进 `cache/undo/`，入撤销栈（最多 20 条），「更多」菜单可回滚；任何删除都经过弹窗。

### 交互细节

- 键鼠：左键长按拖动框选，右键菜单；触屏：长按进菜单或「多选」。
- 剪切 / 移动后源目录立即刷新，不再残留图标。
- `.9.png` 单独识别，解析 `npTc` 的切分线与 padding，可叠加参考线（青 = 拉伸区、琥珀 = padding、红 = 内容区）。
- 版本号运行时从 `PackageManager` 读取，「关于」与设置页脚不再写死。

## 当前能力边界

如实标注，不做可点但无效的假按钮。

**明确不做**
- ARSC / AXML 二进制原地写回。arsc 字符串池 UTF-8/UTF-16 混排，长度变化会牵连全部 offset，本地写回极易产出畸形资源表。修改一律走「导出 XML / 导出工程 → 编辑 → apktool 打包」。
- 把 Python 等运行时装进应用私有目录并执行：Android 10+ 的 W^X（targetSdk ≥ 29 不能 execve 自身数据目录）绕不过去，自检会直接报出来，改用 Termux 路线。
- 注册 `OPEN_DOCUMENT_TREE`：本应用不是 DocumentsProvider，返回普通 `content://` 会让对方 `DocumentsContract` 查询失败，所以网页「上传文件夹」仍走系统选择器。

**依赖外部**
- jadx、baksmali / smali、apktool：需在 Termux 里 `pkg install`，并开启 `allow-external-apps` 与所有文件访问。
- MT 管理器原地编辑：需安装 `bin.mt.plus`，未安装时整条菜单不出现。
- 内置反编译引擎（jadx / Vineflower / Procyon / CFR）未打包。评估结论：jadx 运行需 smali、guava、jcommander 等依赖，增量约 12–18MB，且大量使用 Java 11 API，风险集中在运行时而非体积；插件包接口（`com.explorer.apk.engine` + ContentProvider）已预留。

**身份与权限**
- Shizuku 给的是 shell（uid 2000），不是 root：`/data/data` 下其它应用的数据仍读不到。
- Root 模式需设备已 root、su 已授权，并在设置里手动开启「仅 Root 访问」后点隐藏入口重启。
- ADB 广播通道是导出的，令牌泄露等于把文件操作权限交出去，怀疑泄露就点「更换令牌」。

**平台与实现限制**
- 压缩包内加密条目暂不弹密码框（libarchive 已带 mbedtls，可后续接）。
- TIFF / JPEG XL / SVG 平台本身无解码器，提示改用外部应用。
- Android 11 以下没有系统级模糊，Mica 用固定透底 + 渐变噪声近似。
- MCP 只做工具，没有 SSE 流式通道、resources、prompts、sampling；服务随应用进程存活，进程被回收即停。
- 未实现双窗格与 FTP / SMB 客户端。

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
./gradlew :app:assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

仓库内包含签名用 keystore（`keystore/fluentexplorer.jks`，alias `explorer`，口令 `explorer11`），可直接安装。发布签名证书 SHA-256：`0a066897208ae89a9195e274ade2c77175571ccd3704a5d4660152866a109063`。

## 首次启动

Android 11+ 需在系统弹窗授予「所有文件访问权限」；Android 8.0–10 直接授予存储读写权限。未授权时可点「暂不授予」，仅浏览应用目录。Shizuku 与 ADB 模式都在「设置 → 外部控制」里，未安装或未激活时只显示状态，不弹错。

## 目录结构

```
app/                    应用模块
  src/main/java/com/explorer/apk/
    core/               文件操作、压缩、逆向解析（RevProbe / Arsc / Axml / Dex）、MCP、Shizuku
    core/adb/           ADB 模式（令牌、结果文件、命令模板）
    core/term/          终端会话与组件安装
    ui/                 界面：标签页、菜单、面板、逆向页、选择器、应用管理、MCP、ADB
  src/main/aidl/        Shizuku 用户服务接口 IUserService
  src/main/cpp/         PTY 与 libarchive 原生层
compose-fluent-ui/      Fluent 主题、控件、菜单、Mica/Acrylic
keystore/               发布签名
```

## 依赖与协议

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
| Shizuku API / Provider | 13.1.5 | MIT | shell 身份访问受限目录 |
| 图标素材 | — | CC0 / MIT（Iconify 各图标集） | 文件类型与文件夹图标 |

MCP 服务器、JSON 解析、十六进制查看器、zipalign、DEX / ARSC / AXML 解析均为本项目自实现，不引入额外运行时依赖。外部工具 apktool（Apache-2.0）、jadx（Apache-2.0）、baksmali/smali（BSD-3-Clause）由用户自行在 Termux 安装，不随 APK 分发。

> 免责声明：仅允许对自己拥有、已获得授权的应用进行反编译与修改；不得用于破解他人付费应用或绕过安全机制。

## 变更记录

逐版本变更见 [CHANGELOG.md](CHANGELOG.md)。
