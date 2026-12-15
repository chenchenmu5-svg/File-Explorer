# 变更记录

从 26H2Beta1 起的逐版本记录。更早的 26H2 初版与 1.2.0 变更已合并进 README 的功能描述。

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
  > 该行为已在 Beta8 取消：多选改为自动分类，见下文 Beta8 第 5 节。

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
  > 截至 Beta10.8，结论未变：引擎仍走 Termux，插件包接口（`com.explorer.apk.engine` + ContentProvider）已预留。
- **smali 反汇编 / 回编译**：依赖 baksmali/smali，同上未内置。
- **Arsc 写回、AXML 写回、APK 共存改包名**：需要二进制结构回写，当前以“解包 → 外部 apktool 修改 → 重新打包 → 重签名”流程兜底，界面文案已如实标注。
- **翻译模式**：当前是“按语言配置筛选 + 搜索”的汉化辅助视图，未接在线翻译接口。

### 安全与合规
> 仅允许对自己拥有、已获得授权的 APK 进行反编译与修改。修改他人应用可能违反法律、软件许可与服务条款。

所有改动类操作都写到新文件，不覆盖原包；每次签名 / 对齐 / 打包都有明确的状态反馈。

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

## 26H2Beta10.9（versionCode 24）

新增四块能力：PDF 阅读、元数据面板、代码结构解析、局域网传输。包体积从 6.87 MB 涨到 15.9 MB，主要来自 Pdfium 原生库。

### PDF 阅读（PdfiumAndroid）

- 依赖 `io.legere:pdfiumandroid:1.0.32`（Maven Central 上的维护分支，自带 arm64-v8a / armeabi-v7a / x86 / x86_64 的 `libpdfium.so`）。
- `core/pdf/PdfEngine.kt` 封装会话：`newDocument(pfd[, password])` 打开，`getPageCount()` 取页数，`getPageSize()` 换算渲染尺寸，`renderPageBitmap(doc, bitmap, page, 0, 0, w, h, true)` 出图；退出时 `closeDocument` + 关 fd。
- `ui/PdfViewerScreen.kt`：单页渲染、翻页、首末页、页码跳转（`ExplorerDialog.PdfJump`）、捏合缩放（1–6 倍）、双击 2.2 倍、文档属性、密码输入、错误重试与「交给外部应用」。
- 打开方式：双击 PDF 直接进阅读器，右键「打开方式 → PDF 阅读器（内置 Pdfium）」；原来的「交给外部应用」保留。

### 元数据（ExifInterface + metadata-extractor）

- `core/MetadataReader.kt`：metadata-extractor 遍历 `Metadata.directories` 收集全部标签，再用 `androidx.exifinterface` 补 Make / Model / LensModel / FNumber / ExposureTime / ISO / FocalLength / Flash / WhiteBalance / DateTimeOriginal / 尺寸 / Software / Orientation / GPS 经纬度，按目录分组、单值截断 240 字符。
- 入口三处：图片查看器工具栏「元数据」、右键「元数据 / 完整 EXIF」（图片、PDF、视频）、PDF 属性页。
- `ExplorerDialog.Metadata` 对话框：文件大小、相机摘要（机型 · ISO · 光圈 · 快门）与分组标签列表。

### 代码结构（TreeSitter）

- 依赖 `io.github.bonede:tree-sitter:0.26.6` 与 Java / Python / Kotlin / JSON 语法包。
- `core/code/CodeOutline.kt`：`treeSitter()` 建 parser、setLanguage、遍历 `TSNode`，按节点类型识别类 / 接口 / 枚举 / 记录 / 对象 / 方法 / 函数与 JSON 的 `pair` 键；`scan()` 是不依赖原生库的关键字 + 缩进扫描器，作为默认与兜底。
- `core/code/TreeSitterService.kt` 跑在独立 `:ts` 进程，结果用 `ResultReceiver` 回传，原生库加载失败只影响该进程。
- 编辑器工具栏「结构」：先显示内置扫描结果，再可选「TreeSitter 解析（实验）」；点击某条按 `行号 / 总行数 × scroll.maxValue` 跳到大致位置。
- 如实说明：上游只提供 glibc 原生库，Android（bionic）加载会失败，因此实际运行时走扫描器；打包时已剔除 jar 里的 macOS / Windows 原生库。

### 局域网传输（LocalSend 兼容）

- `core/lansend/`：`LanSendDiscovery`（组播 224.0.0.167:53317、3 秒广播、12 秒过期、手填 IP 探测）、`LanSendServer`（ServerSocket 上的最小 HTTP：info / register / prepare-upload / upload / cancel，令牌校验，流式落盘）、`LanSendClient`（prepare-upload → 逐文件 upload，64KB 分块）、`LanSendModels`（请求解析、响应封装）。
- `ui/LanSendScreen.kt`：本机名称 / 地址 / 指纹、接收开关、自动接受、待确认会话卡片（接受 / 拒绝，60 秒超时）、接收进度、附近设备列表与「发送」、手动 IP 连接、150dp 日志窗、打开接收目录。
- 入口：「更多 → 局域网传输」（trailing `LocalSend`）。发送对象是主界面当前选中的文件。
- 只做 HTTP 模式，对方需关闭 LocalSend 的「加密」；HTTPS 自签名链路未实现，传输明文。

### 其他

- 版本 26H2Beta10.9 / versionCode 24；release 打开 R8，新增 `-keep` 规则：`com.drew.**`、`io.legere.pdfiumandroid.**`、`org.treesitter.**`。
- `packaging.resources.excludes` 增加 `lib/*.dylib`、`lib/*.dll`、`lib/x86_64-linux-gnu-*`，避免把桌面平台原生库打进 APK。
- 新增清单项：`.core.code.TreeSitterService`（`android:process=":ts"`）。

### 验证

`aapt2` 核验 versionCode 24 / 26H2Beta10.9 / minSdk 26 / targetSdk 36；`apksigner verify` 通过，证书 SHA-256 未变；APK 15.95 MB，含 `lib/arm64-v8a/libpdfium.so`（4.77 MB）、`lib/armeabi-v7a/libpdfium.so`（3.19 MB）；dex 字符串核对到 PDF 阅读器、局域网传输、代码结构、元数据入口、prepare-upload 等。PDF 渲染、LocalSend 收发、TreeSitter 加载未在真机验证。

---

## 26H2Beta10.10（versionCode 25）

### 修复：图片压进压缩包后解压丢图

- **成因**：压缩与解压两端都优先走 libarchive 的原生写入 / 读出。原生写入一旦把条目数据写短（声明长度与实际字节不一致），整个过程不报错，读回时拿到的是 0 字节成员；而 `ArchiveOps.extract` 只要原生返回 success 就直接 `return`，于是解出一个只有目录、没有照片的文件夹，状态栏还显示「已解压」。另一条触发路径是目标目录名撞车：`照片.jpg.zip` 用 `substringBeforeLast('.')` 剥后缀得到 `照片.jpg`，正好是原图本身，`mkdirs()` 失败后每条成员都写不进去。
- **压缩侧**：ZIP / 7Z / TAR / TAR.GZ / TAR.BZ2 / TAR.XZ 改由 `java.util.zip`、commons-compress 写出，字节行为确定；libarchive 只保留 TAR.ZST / TAR.LZ4 / 裸流 GZ、BZ2、XZ、ZST，并在写完后回读比对条目名与长度，不一致就删包并回退。
- **解压侧**：ZIP 改走 `ZipFile`，复制过程中计算 CRC32 并与条目声明值比对，同时校验实际字节数；损坏成员删除并计入失败，不再静默留空。任一格式的 Java 链路失败后仍会尝试 libarchive，加密 ZIP 等才有机会成功。
- **目录名**：`archiveBaseName()` 按完整后缀（`.tar.gz`、`.zip`、`.7z` …）剥离；目标被同名文件占用时改用「名字 (解压)」，不再把成员往一个文件路径底下写。
- **libarchive 兜底**：写出后校验条目长度，短了就删文件计失败；整包一个文件都没解出时返回失败而不是 success，让上层继续走备用链路。

### 修复：图片查看器点旋转闪退

- **成因**：`ImageDecode.rotate()` 在返回新位图前 `bitmap.recycle()` 了旧图，而查看器的 `original` 与 `bitmap` 常常是同一个对象，Compose 在下一帧仍要绘制这张图，Skia 直接抛 `Canvas: trying to use a recycled bitmap`。
- **改法**：`rotate()` 不再回收入参，只返回旋转后的新图，失败（内存不足）返回 null；查看器改用 `next == null` 判断并提示「旋转失败：图片过大，内存不足」。绘制层再加一道 `takeIf { !it.isRecycled }`，任何已回收的位图都不会交给 Canvas。
- 删掉从未参与绘制的 `rotation` 浮点状态，旋转只烘焙进像素，避免和缩放矩阵叠加。

### 验证

`aapt2` 核验 versionCode 25 / 26H2Beta10.10 / minSdk 26 / targetSdk 36；`apksigner verify` 通过，证书 SHA-256 与上一版一致（可覆盖安装）；APK 15.95 MB。dex 字符串核对到「旋转失败」「个损坏被跳过」「解压失败：」「压缩包内没有文件」。

---

## 26H2Beta10.11（versionCode 26）

### 新增：Android VectorDrawable 双模式预览

- **根标签判定**：双击 `.xml` 先读文件头（跳过 BOM、`<?xml?>` 声明、注释），第一个标签是 `<vector>` 才进矢量预览；`<LinearLayout>`、`<manifest>`、`<resources>`、`<shape>` 等其它 xml 一律照旧进文本编辑器，右键菜单也不会出现矢量入口。
- **解析器**：新增 `core/vector/VectorDrawable.kt`，用 `XmlPullParser` 解析 `width / height / viewportWidth / viewportHeight / alpha`，递归处理 `<group>`（rotate / pivotX / pivotY / scaleX / scaleY / translateX / translateY）与组内 `<clip-path>`，`<path>` 支持 `pathData`、`fillColor`、`fillAlpha`、`strokeColor`、`strokeAlpha`、`strokeWidth`、`strokeLineCap`、`strokeLineJoin`、`strokeMiterLimit`、`fillType`（evenOdd）、`trimPathStart / End / Offset`。`pathData` 交给 `androidx.compose.ui.graphics.vector.PathParser` 转成 `PathNode`，最后组装成 `ImageVector`。
- **无法解析的属性不隐瞒**：`@color/…`、`?attr/…`、`<aapt:attr>` 里的渐变在纯文件里查不到资源表，一律进 `warnings`，在预览左下角显示「N 项属性已忽略」，预览底部再列前两条具体原因。
- **预览页**：`ui/VectorViewerScreen.kt`，`rememberVectorPainter` 渲染矢量（缩放不糊），双指缩放 0.4×–12×、拖动平移、双击 2.5× 放大 / 复原，左下角显示缩放比例与路径数，标题栏显示 viewport 尺寸、路径条数与文件大小。
- **源码视图**：右上角「查看源码」切换，源码页「返回预览」切回；复用 `SyntaxHighlight`，新增 `Lang.Xml`——标签名、属性名、属性值、注释、`&entity;` 各一色，跟着浅色 / 深色主题走；带行号、横向不折行、可长按选择复制，超过 2 MB 只读前 2 MB 并提示。
- **失败处理**：根标签不是 `<vector>`、`pathData` 语法错误、viewport 缺失或 ≤ 0、没有任何 `<path>`，都会先弹「无法渲染矢量图」说明具体原因，再自动切到源码视图；此时预览按钮提示只能看源码，不会白屏也不会崩溃。
- **解析器实现细节**：`ImageVector.Builder.addGroup(...) / addPath(...) / clearGroup()` 手动维护分组栈，避免 `group { }` DSL 在事件驱动解析里难以对齐嵌套层级。

---

## 26H2Beta10.12（versionCode 27）

### 新增：OTG U 盘 / 可移动存储（主包内置）

- `core/storage/RemovableVolume.kt`：卷的只读快照（uuid / 名称 / 挂载点 / 容量 / 是否挂载 / 是否已授权）。内置存储不会构造出这个对象。
- `core/storage/VolumeMonitor.kt`：枚举 `StorageManager.storageVolumes`，只保留 `isRemovable && !isEmulated`；挂载点取 `StorageVolume.directory`（API 30+）或 `/storage/<uuid>`；个别 ROM 不暴露卷时退回扫 `/storage` 并排除 `emulated`、`self` 与内置存储自身。变化通过 `StateFlow` 交给 UI，同时回调给插件事件总线。
- `core/storage/ModernStorage.kt`：SAF 封装。`openTreeIntent()` 起 `ACTION_OPEN_DOCUMENT_TREE`，`takePersist()` 取持久权限并记下卷 uuid，`treeFor / isGranted / release` 负责查询与释放。`com.google.modernstorage:*` 在 Maven Central 无任何产物，无法固定版本，因此按同职责自写，未把不存在的依赖写进构建脚本。
- `core/storage/SafeEject.kt`：安全弹出四步——清缩略图缓存与 SAF 授权 → Shizuku 或 root 执行 `sm unmount public:<uuid>` → 反射 `StorageVolume.createUnmountIntent` → 兜底跳系统存储设置。公开 SDK 37 的 `android.jar` 里没有卸载卷的方法，前三步属未公开能力，失败时如实提示而不是假装成功。
- 侧边栏新增固定分组「可移动存储」：U 盘图标 + 卷名 + 容量进度条，点进卷根目录复用现有文件列表与全部操作；长按出菜单（打开 / 添加到主页 / 授权 / 安全弹出）。
- 主页新增「可移动存储」磁贴：仅显示用户手动固定的卷，样式与文件夹磁贴一致，右下角 U 盘角标。
- 权限失效时条目降级为「未授权」并提供重新授权；所有存储异常都收敛成状态栏提示。

### 新增：FEP / NFEP 插件框架

- 格式：`.fep`（FE Plugin，Yesterday 加载器）与 `.nfep`（New FE Plugin，Ftjao 加载器）。包是自定义二进制容器，magic `FEPK`，含 `manifest.fep` 与可选 `plugin.dex`、图标、资源；后缀是第一道路由判断。
- `PluginManifest` + `PluginManifestParser`：解析 id / name / version / min_fe_version / author / license / description / ftjao_required / capabilities；id 必须反向域名且不重复，未知能力名直接判失败，`min_fe_version` 与当前版本按 `26H2BetaN` 规则比对。
- `YesterdayLoader`：能力白名单九项（file_select / menu_hook / sidebar_hook / home_card / setting_page / shizuku_query / event_bus / hash / mime），清单写 `ftjao_required=true` 或声明高危能力一律拒绝加载；单插件异常只禁用自身钩子。
- `FtjaoLoader`：需设置页「允许 Ftjao 高风险插件」总开关，且每个 `.nfep` 加载前弹风险确认；额外开放 block_raw_access / root_shell / external_command / long_running_stream，插件上下文独享 `BlockApi` 与 `runRootCommand`；任一 `.nfep` 回调崩溃则全部 `.nfep` 下线，`.fep` 不受影响。
- 公开 API：`FEPlugin`（onLoad / onUnload / onDestroy）与 `FEPluginContext`（resolveEntry、openFileSelector、openDirectory、getInputStream / getOutputStream、四类 UI 注册钩子、Shizuku / Root 状态、`subscribeEvent`、`calculateHash`、`getMime`、`log`）。
- 事件常量：`volume_mount`、`volume_unmount`、`file_selected`、`complete_copy`、`app_ready`，由主包在对应时机派发。
- 新增插件管理页（更多菜单 →「插件管理」）：列出插件、加载器类型、能力、状态与失败原因，支持启停、重新扫描、跳转插件目录；设置页新增 Ftjao 总开关与插件管理入口。
- 插件目录：`/sdcard/Android/media/com.explorer.apk/plugins`；ProGuard 对 `core.plugin` 与 `core.storage` 全保留，避免 R8 破坏对外接口与反射调用点。

### 变更

- 新增依赖 `androidx.documentfile:documentfile:1.0.1`（Apache-2.0），用于 SAF 文档树。
- `Thumbnails` 增加 `clear()`，安全弹出与存储切换时清空位图缓存。
- README 补齐可移动存储与插件两节，以及这两块的实现边界（广播代替 `@hide` 监听、无公开卸载 API、ModernStorage 依赖不可用）。

### 验证

`aapt2` 核验 versionCode 27 / 26H2Beta10.12 / minSdk 26 / targetSdk 36；`apksigner verify` 通过，证书 SHA-256 `0a0668…9063` 与之前一致（可覆盖安装）；APK 16.0 MB。dex 字符串核对到「可移动存储」「安全弹出」「插件管理」「Ftjao」「manifest.fep」「FEPK」。

未做真机与模拟器回归：U 盘插拔、SAF 授权弹窗、安全弹出、插件加载与插件管理页交互仅完成编译与产物级验证，实际表现需在设备上确认。

---

## 26H2Beta10.13（versionCode 28）

### 新增：插件弹窗接口

- `FEPluginContext` 增加 `showDialog(title: String, message: String)`。插件没有自己的 Activity / Window，这是唯一的界面出口：主包用与系统一致的 `FluentDialog` 渲染，跟随浅色 / 深色主题，单个「确定」按钮。
- `PluginHost.attachDialog(...)` 接到 UI，`ExplorerState.pluginDialog` 持有当前弹窗，`ExplorerScreen` 统一渲染并接入返回键。

### 新增：插件开发文档与示例插件

- `docs/plugin-dev-guide.txt`：两种加载器的选择依据、容器逐字节格式、`manifest.fep` 全字段与校验失败对照表、能力清单、生命周期与异常隔离规则、`FEPluginContext` 全部方法、事件派发实况、`.nfep` 专章、排错表、发布检查清单、完整示例源码与打包脚本。
- `samples/plugin-dialog/`：可直接安装的弹窗示例（`manifest.fep` + `FEPlugin.java` + `pack.py` + `build.sh`，产物 `弹窗示例.fep` 4,449 字节）。加载时弹窗，并往文件右键菜单追加「示例：查看选中项」，点击显示名称 / 路径 / 大小 / MIME。

### 变更

- ProGuard 增加 `-keep class com.explorer.apk.core.FileEntry { *; }`：插件按 getter 名调用 `getName()` / `getPath()`，不保留会在 R8 后被改名，导致 `NoSuchMethodError`。

### 验证

`aapt2` 核验 versionCode 28 / 26H2Beta10.13 / minSdk 26；`apksigner verify` 通过，证书 SHA-256 与之前一致。示例插件以主包 `:app:compileReleaseKotlin` 产物为 classpath 编译，`d8` 输出 dex 038，`pack.py --unpack` 可还原出 `manifest.fep` 与 `plugin.dex`。插件加载、弹窗、菜单项未在真机上验证。

---

## 26H2Beta10.14（versionCode 29）

### 修复：插件管理页点「导入插件包」后应用直接退出

- **成因**：导入按钮用 `startActivity(ACTION_OPEN_DOCUMENT)` 拉起系统选择器，而 FE 自己就注册了这个 action。选择器里选到 FE 时，FE 以一个 `PickRequest` 的身份重新进入自己：整屏被替换成文件选择页，选中插件包后 `deliverPick` 执行 `finish()`，把唯一那个 Activity 结束掉——看起来就是「点导入直接崩了」。
- **改法**：导入改走应用内选择器 `PluginImportDialog`：默认从 Download 起，可上翻目录，只列文件夹与 `.fep` / `.nfep`，点文件即复制进 `/sdcard/Android/media/com.explorer.apk/plugins` 并重新扫描，结果写状态栏。全程不再调系统选择器，也不会触发 FE 自己的 `OPEN_DOCUMENT`。
- 顺带修掉一处状态观察错误：风险确认弹窗原来读 `host.pendingRisk.value`，不在组合内观察，`.nfep` 登记后弹窗不会出现；改为 `val pending by host.pendingRisk`。

### 新增：出现在系统「打开方式」，选中后定位到文件位置

- `AndroidManifest.xml` 为 `MainActivity` 增加两个 `ACTION_VIEW` 过滤器：`content` 与 `file` 两种 scheme，`mimeType="*/*"`。别的应用点「打开方式」即可看到 File Explorer。
- 新增 `core/UriPaths.kt`：`content://` → 本地路径三级还原 —— `DocumentsContract.getDocumentId`（`primary:` 与 `1A2B-3C4D:` 两种卷前缀）、MediaStore / 下载管理器的 `_data` 列、真实存在的绝对路径兜底。`file://` 直接取 path。还原失败返回 null。
- `MainActivity` 新增 `extractRevealPath`，在 `onCreate` / `onNewIntent` / `onResume`（带去重）三处解析，交给 `ExplorerState.revealInFolder(path)`：跳到父目录、选中该文件、状态栏提示「已定位 xxx」。
- **只定位不自动打开**：FE 打开文件时可能又交给外部应用，外部应用再回 FE 会形成来回跳，所以这条链路只做定位。

### 验证

`aapt2` 核验 versionCode 29 / 26H2Beta10.14 / minSdk 26，manifest 内 4 个 `ACTION_VIEW` 过滤器；`apksigner verify` 通过，证书 SHA-256 与之前一致；APK 16.0 MB。导入流程、风险弹窗、打开方式定位均未在真机验证。

---

## 26H2Beta10.15（versionCode 30）

### 修复：插件页「导入」后整个应用瞬间闪退（无堆栈）

- **成因**：`PluginDex.load` 把插件 dex 固定写到 `codeCacheDir/plugin_dex/<id>.dex`。每次扫描（启动一次、点刷新一次、导入后再扫描一次）都用 `writeBytes` 覆盖同一个路径，而上一轮的 `DexClassLoader` 还 mmap 着那个文件。覆盖已映射的 dex 会让进程直接 SIGBUS，表现就是点下按钮的瞬间应用消失、logcat 里没有 Java 堆栈。
- **改法**：每次加载写入唯一文件名 `<id>-<时间戳36进制>-<序号>.dex`，写完再 unlink 同 id 的旧文件（Linux 上已映射的 inode 在 unlink 后仍然有效）。这样重新扫描、重复导入都不会再踩到已映射区域。
- **兜底**：`PluginHost.safeScan()` 包住整个扫描过程，任何未预料的异常只记日志并返回上一次的快照；启动扫描、插件页刷新、导入后扫描都改走它，不再让异常冒到协程外把进程带走。
- **导入交互**：插件包列表改为「选中 → 点导入」两步，选中行高亮，「导入」按钮在未选中时不可点，避免误触直接触发一次扫描。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 30 / 26H2Beta10.15；`apksigner verify` 通过，证书 SHA-256 未变。SIGBUS 的修复属静态推理（覆盖 mmap 文件是已知的致命操作），未在真机上复现与回归。

---

## 26H2Beta10.16（versionCode 31）

### 新增：插件管理页可禁用、可删除

- `PluginHost.remove(id)`：先调插件的 `onUnload`，再丢弃它的 context（菜单、侧边栏、主页卡片随之撤销），然后删除插件包文件，最后刷新列表。不触发全量重扫，避免其它插件被重新 `onLoad`、重复弹窗。
- 插件行新增「禁用 / 启用」与「删除」两个按钮，和原来的开关并存——开关适合随手切，按钮适合窄屏点按。删除前有二次确认弹窗，写明会永久删掉哪个包文件。

### 修复：未插入的 U 盘仍出现在侧边栏与主页

- **成因**：`VolumeMonitor` 枚举 `StorageManager.storageVolumes` 时没有按挂载状态过滤，拔掉的卷仍以 `state = unmounted / ejecting` 留在列表里；`/storage` 兜底扫描也不校验目录可读。
- **改法**：只收 `state == MEDIA_MOUNTED` 且挂载点目录存在的卷；兜底扫描要求 `canRead()` 且 `listFiles()` 非空。拔掉即从列表消失，侧边栏「可移动存储」分组随之隐藏。

### 修复：打开 3D 模型整个应用无响应

- **成因**：`.obj / .stl / .fbx / .gltf / .glb / .dae / .3ds / .blend / .ply` 在 `openEntry` 里落到 `else` 分支，被当成文本交给内置编辑器。编辑器把全文交给 `SyntaxHighlight` 生成 `AnnotatedString`，这一步在主线程，几十 MB 的二进制模型直接把主线程堵死，表现就是 ANR。
- **改法**：`FileTypes.isModel3d` 识别 3D 扩展名，`openEntry` 改为交给外部应用打开；没有可用外部应用时状态栏如实说明「3D 模型暂不支持内置预览」。
- **顺带加固**：新增 `openInEditor(file)` 闸门，超过 8 MB 的文件不再进编辑器（状态栏提示体积与替代做法），双击分派和「打开方式 → 文本编辑器」都走这道闸门。此前任意大二进制文件都能触发同一类卡死。

### 新增：测试用插件 `插件自检.fep`

- 工程在 `samples/plugin-selftest/`，`build.sh` 一次产出 `.fep`。加载即弹窗报告插件 ID、加载器、Shizuku 状态码、Root 状态码；长按任意文件菜单多一项「自检：查看详细信息」，读出 MIME、大小、SHA-256、可读性与事件回执计数。只读，不改任何文件。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 31 / 26H2Beta10.16 / minSdk 26；`apksigner verify` 通过，证书 SHA-256 未变。自检插件在 JDK 17 + d8 下编译打包成功（6,509 字节，2 个条目）。上述改动均未在真机验证。

---

## 26H2Beta10.17（versionCode 32）

### 新增：Ultraf —— Yesterday 的脚本子模式

- 清单新增 `runtime` 字段，取值 `dex` / `ultraf`。不写等价于 `dex`，历史插件一个字节都不用改。**没有新后缀、没有第三个加载器**，产物依旧是 `.fep`。
- `runtime = ultraf` 时，Yesterday 不再找 `plugin.dex`，改读包内的 `main.js`（UTF-8，上限 1 MB），交给 QuickJS 执行。`.nfep` 里写 `ultraf` 直接报「runtime=ultraf 只能用于 .fep」。
- 能力校验完全复用 Yesterday：在清单解析阶段判，高危四项照旧拒绝；脚本拿不到 `getInputStream` / `getOutputStream` / `runRootCommand`。
- 脚本 API 只暴露 Yesterday 的子集：`fe.log / dialog / mime / hash / shizukuStatus / rootStatus / openDirectory / openFileSelector / onFileLongClick / menu / sidebar / homeCard / settingPage / on`，`FileEntry` 以 JSON 快照形式传入。
- 生命周期托管：禁用、删除、重新扫描都会 `close()` 掉引擎并丢弃全部钩子；脚本抛异常按 Yesterday 规则只停自己。
- 插件管理页加载器显示为 `Yesterday (Ultraf)`，与 DEX 插件一眼可分。新增示例工程 `samples/plugin-script/`（`manifest.fep` + `main.js`，产物 `脚本示例.fep` 1,522 字节）。

### 新增：内置 3D 模型预览（SceneView / Filament）

- 依赖 `io.github.sceneview:sceneview:3.5.1`（Apache-2.0，纯 3D，不含 ARCore）。
  - 4.79.0 用 Kotlin 2.4 编译，主包是 Kotlin 2.2.10，元数据版本读不了；3.6.x 用 Compose 1.10 编译，主包是 Compose 1.9.0，运行期会 NoSuchMethodError。3.5.1 是 Kotlin 2.1 + Compose 1.8 编译，向上兼容，所以锁这个版本。
- `openEntry` 新增 3D 分支：`glb / gltf` 直接渲染，`obj / stl` 先转 GLB 再渲染，`fbx / 3ds / dae / blend / ply` 交给外部应用。
- 输入走 `FileEntry`，本地路径用 `FileInputStream`、SAF 用 `ContentResolver`，统一落一份到 `cache/model3d`；gltfio 只认文件或内存缓冲，不认流。
- 新增 `MeshConvert`：OBJ（含负数索引、多边形扇形三角化、缺失法线按面补）与 STL（二进制按 `84 + 50×n` 判定，ASCII 走文本解析）转成最小 GLB；`GlbWriter` 只写 POSITION + NORMAL + uint32 索引。
- 超过 30 万三角面弹「模型过大，预览可能卡顿」，超过 200 万直接拒绝解析。
- 手势由 SceneView 的相机操纵器负责：单指旋转、双指缩放平移、模型自动居中。

### 体积

APK 从 16.0 MB 涨到 30.7 MB，主要来自 Filament 的三个 `.so`（arm64 约 6.1 MB、v7a 约 4.9 MB）与 SceneView 的环境贴图（约 3.6 MB）。若要压回去：按 ABI 拆包（arm64 单包可省约 7 MB），或把 `neutral_ibl` / `skybox` 换成自建环境光。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 32 / 26H2Beta10.17 / minSdk 26；`apksigner verify` 通过，证书 SHA-256 未变；dex 内确认 `registerMenuHook`、`SceneScope`、`QuickJs` 均被 keep 规则保住。`脚本示例.fep` 用 `pack.py --unpack` 回读，两个条目完整。
**未验证**：QuickJS 桥接（`set(name, Class, value)` 的反射映射）、SceneView 渲染与手势、OBJ/STL 转换的正确性，都需要真机。本机无设备也无模拟器。

---

## 26H2Beta10.18（versionCode 33）

### 修复：没插 U 盘，侧边栏照样显示「U 盘」，点进去落在 SD 卡

- **成因**：`VolumeMonitor` 在 StorageManager 没枚举出可移动卷时，会退回扫 `/storage` 下的目录，并把每个目录都当成 U 盘、标签写死「U 盘」。SD 卡的挂载点正好在那儿，于是「U 盘」实际是 SD 卡根目录——点进去当然落到 SD 卡。同一个路径还同时在「此电脑」里以「SD 卡」出现，因为 `FileRepository.storageVolumes()` 把 `/storage` 下所有目录都列了一遍。
- **改法**：
  - 删掉 `/storage` 兜底扫描。系统不认识的卷不显示，宁缺毋滥。
  - 新增 `UsbStorage`：按 `/proc/mounts` 取挂载设备 → `/sys/dev/block` 判定总线，`/usb` 是 U 盘、`/mmc` 是 SD 卡；vold 的 dm 设备看不出总线时按容量与 `/sys/block/sd*` 比对。判不出来一律 false。
  - 「可移动存储」只收 USB 卷；「此电脑」排除 USB 卷，两边不再重复。
  - 同一挂载点按路径去重（原来是按 uuid，`null` uuid 会串）。
  - 刷新比较从 `uuid` 改成 `path`，换盘但容量相同也能触发刷新。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 33 / 26H2Beta10.18；`apksigner verify` 通过，证书 SHA-256 未变。USB / SD 判定依赖 `/proc/mounts` 与 `/sys`，未在真机上验证，插拔各试一次即可确认。

---

## 26H2Beta10.19（versionCode 34）

### 新增：压缩设置密码，加密包解压时提示输入密码

- **加密压缩**：压缩对话框新增密码与确认密码两栏，勾上就走 AES-256。实现换成 `net.lingala.zip4j:zip4j:2.11.5`（Apache-2.0），JDK 的 `ZipOutputStream` 本身不具备加密能力。
- **格式边界**：只有 ZIP 能加密。选 7Z / TAR / GZ 时密码栏会写明「此格式无法加密」，硬传密码会直接返回「只有 ZIP 支持设置密码」，不会生成一个假装加密的普通包。
- **解压加密包**：`ArchiveOps.isEncrypted()` 先看是否为加密包，是就返回 `passwordRequired`，界面弹密码框重试，密码错误提示「密码不正确」而不是抛底层异常。ZIP（AES / ZipCrypto）与 RAR（junrar）可解；7z 的加密头目前没有 passphrase 通道，如实提示不支持。
- **密码不落盘**：只在当前这次操作里用，不写 SharedPreferences、不进日志。

### 新增：压缩包当文件夹用，双击进去能直接改内容

- `ArchiveScreen` 重写为分层浏览：面包屑 + `..` 上一级，目录优先排序，进入方式与普通文件夹一致；不再是以前那种把全部条目平铺成一列。
- **可编辑**：ZIP 容器（zip / jar / cbz / xpi / zipx）新增「编辑」模式，可以「添加文件」把任意文件写进当前目录，也可以逐条删除；同名文件写入即覆盖。zip4j 先写临时文件再替换，中途失败不会把原包写坏。
- **不可编辑的格式**：7z / tar / gz 这类没有目录索引、改动就得整包重写的格式，标题栏标注「只读」，编辑按钮不出现，不会放一个点了没反应的假按钮。
- 单个条目点开仍走「解到缓存后打开」，加密包会带密码解出；包内嵌套的压缩包也能显示各自的格式图标。

### 新增：每种压缩格式一套图标

- 新增 `ui/ArchiveGlyph.kt`，按格式分三套外形：容器类（zip / 7z / rar / jar / cab / lzh…）用折角打包纸，单流压缩类（gz / bz2 / xz / zst / lz4）用带压缩带的管状块，光盘映像类（iso / wim）用扇区圆环；zip 另画拉链齿。配色与文字标识逐格式独立，共 20 余种，互不重复。
- 图标是 Compose Canvas 现画的矢量，不占包体积；小于 20dp 时自动省略文字只留形状和颜色，避免糊成一团。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 34 / 26H2Beta10.19；`apksigner verify` 通过，证书 SHA-256 未变。
**未验证**：加密压缩与解压、包内增删、图标实际观感都需要真机确认。本机无设备也无模拟器。7z 加密解压是本轮明确的能力缺口，不是 bug。

---

## 26H2Beta10.20（versionCode 35）

### 修复：10.19 的压缩密码是假的，加密包解压也不弹密码框

两个独立问题叠在一起，表现都是“密码没用”。

- **密码根本没写进包**：zip4j 2.11 的 `ZipParameters` 里，`encryptionMethod` 只是“用哪种算法”的说明，真正决定加不加密的是 `isEncryptFiles`。10.19 只设了前者，于是包被正常写出来、但条目是明文，`isEncrypted()` 返回 false——密码看起来设了，其实一个字节都没加密。现在 `writeZipEncrypted` 与包内新增条目都显式打开 `isEncryptFiles`，并已在 JVM 上验证：生成的包条目为 AES-256，无密码提取抛 `WRONG_PASSWORD`，JDK 的 `ZipFile` 直接读不了（`invalid CEN header`），给对密码能取回原文。
- **密码框被整页盖住**：`ExplorerDialogHost` 原来挂在压缩包管理器、编辑器、终端这些全屏页之前，全屏页一铺上来，对话框就压在最底下。在压缩包里点「解压全部」时密码框确实创建了，只是看不见，看起来像“什么都没弹”。现在对话框与插件弹窗统一移到最外层最后绘制。
- **顺带**：`extract()` 在标准路径失败时用 `looksLikePassword()` 兜底识别缺密码（`PasswordRequiredException`、`invalid CEN header`、含 password/encrypted 的报错），加密头 7z 也能识别出来；密码错误重试时压缩包界面不再被关掉。

### 修改：新建标签页落在内部存储

`newTab()` 默认路径由「当前标签的目录」改为内部存储根目录（`Environment.getExternalStorageDirectory()`）。以前点「+」只是把当前目录复制一份出来，看着像同一个文件夹开了两遍。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 35 / 26H2Beta10.20；`apksigner verify` 通过，证书 SHA-256 未变。加密写包、无密码拒绝提取、正确密码还原原文已在 JVM 上用同一个 zip4j 版本跑通。真机仍需确认弹框时机与中文路径加密包的读取。

---

## 26H2Beta10.20（versionCode 35）

### 修复：压缩密码是假的，压缩包根本没有加密

- **成因**：zip4j 2.x 只设 `encryptionMethod = AES` 不会加密，必须同时把 `ZipParameters.encryptFiles` 打开。10.19 漏了这个开关，写出来的仍是明文包，`isEncrypted()` 当然判为 false，解压自然也不会弹密码框。已在 JVM 上用 zip4j 2.11.5 复现并验证：设 `setEncryptFiles(true)` 后 `isEncrypted=true`、错密码抛 `WRONG_PASSWORD`、正确密码可解。
- **改法**：`writeZipEncrypted()` 与 `addEntries()` 里的 `ZipParameters` 都显式 `isEncryptFiles`，前者恒为 true，后者跟随是否输入密码。
- 顺带补上 7z 的加密探测：头部加密读目录会抛 `PasswordRequiredException`，内容加密则读首字节时抛，两种情况都判为已加密，走同一套密码框，而不是丢一句英文异常。

### 修复：新建标签页显示成「0」

- 内部存储根目录的目录名是 `0`，`titleFor()` 直接用 `File(path).name`，新标签就写成「0」，看起来像另开了一个同地址的文件夹。现按路径识别内部存储根目录，标签标题固定为「内部存储」。
- 已经有标签停在内部存储时，再点「+」直接切到那个标签，不再复制一份相同的目录；「在新标签页中打开」某个子目录仍然照常新开。

### 改进：压缩包图标改用现成素材

- 10.19 那套图标全是手绘，方向错了。现在 zip / 7z / rar / tar / gz / tgz / bz2 / xz / iso / cab / jar / war / xpi / deb / rpm 用 `file-icon-vectors 1.0.0`（MIT）的现成图标，转成 VectorDrawable 放进 `res/drawable`，图形未改动。
- 同容器别名复用真实图标：cbz → zip、cbr → rar、cb7 → 7z、cpio / xar → tar、lzma → xz。
- 只有 zst / lz4 / lz / lzh / lha / wim 在开源图标库里确实没有素材，才按折角纸 + 主色 + 标识块自绘，视觉语言与素材一致。
- 许可说明写在 `THIRD-PARTY-NOTICES.md`。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 35 / 26H2Beta10.20；`apksigner verify` 通过，证书 SHA-256 未变。
**未验证**：真机上的加密压缩、解压弹框、图标观感。zip4j 的加密行为已在 JVM 上单独验证过，Android 侧只差设备。

---

## 26H2Beta10.21（versionCode 36）

### 加密改成写完自检，不再可能出现“假加密”

- `compress()` 写完带密码的 ZIP 后立刻回读 `isEncrypted`；检测到没加密就删掉产物并报「加密失败：写出的压缩包没有被加密，文件已删除」，不会再留一个看着像加密、其实明文的包。
- 压缩成功且带密码时，状态栏明确写「已创建 xxx.zip（AES-256 加密）」，便于当场确认。
- 在 JVM 上补测了“整个文件夹加密”的路径：`addFolder` 写出的条目一律 `encrypted=true`，错密码抛 `Wrong Password`。

### 解压前先要密码

- `extractArchive()` / `extractTo()` 在动手之前先探测 `isEncrypted()`，是加密包就直接弹密码框，不再先解一遍、失败了才弹（旧逻辑在目录不可写、包损坏等情况会先报别的错，把密码框挡掉）。
- 标题行与解压入口共用同一个 `ArchivePassword` 对话框，密码错误时提示「密码不正确」并可重试。

### 新建标签页固定落在内部存储

- `newTab(path = internalRoot())` 改成 `newTab()`（无参数，恒定内部存储）+ `newTabAt(path)`（右键「在新标签页中打开」专用），彻底去掉“默认参数被调用方传当前目录”的可能。
- 已有标签停在内部存储时，点「+」直接切到那个标签，不重复开同地址目录。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 36 / 26H2Beta10.21；`apksigner` 证书 SHA-256 未变。加解密行为在 JVM 上用 zip4j 2.11.5 验证；本机无设备无模拟器，真机仍需你确认一次。

---

## 26H2Beta10.22（versionCode 37）

### 加密改成自己按规范写，并用另一套实现反向验证

反馈是“只有本应用要求密码，换个文件管理器直接就能解”。这次不再依赖 zip4j 的写出器：

- 新增 `core/ZipAesWriter.java`，按 WinZip AES（AE-2）规范手写加密 ZIP：`salt(16) + 校验值(2) + AES-CTR(Deflate 数据) + HMAC-SHA1(10)`，PBKDF2-HMAC-SHA1 1000 次派生 `encKey / macKey / pv`，压缩方法 99，`0x9901` extra 字段记录真实方法与 AES-256 强度。只依赖 JDK / Android 都有的 `javax.crypto`，没有第三方写出器参与。
- 写完立即双验证，任一不通过就删包报错：① JDK 的 `java.util.zip` 必须打不开（能读出来就说明是明文）；② 用 zip4j 带密码能读出一个条目（说明 salt、密码、HMAC 都对得上）。失败提示「加密失败：…，文件已删除」，不会再留下假加密包。
- 在 JVM 上用同一个 `ZipAesWriter` 实测：生成包被 JDK 拒绝（`invalid CEN header (encrypted entry)`）、zip4j 判定 `encrypted=true`、错密码抛 `Wrong Password`、正确密码解出内容一致；再把文件追加进该包（走 zip4j 写出）后整体解密，条目全部正常。Info-ZIP 的 `unzip` 列出条目但拒绝解压（提示需要 PK 5.1），说明 AES 标记是标准写法，不是私有格式。

### 兼容性说明

AES 加密的 ZIP 属于 ZIP 5.1 特性：支持 AES 的管理器（ZArchiver、MT 管理器、7-Zip、WinRAR 等）打开时会要求密码；只支持传统 ZipCrypto 的老工具会直接报“不支持的压缩方法”，也不会明文解出来。这是格式本身的边界，不是应用行为差异。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 37 / 26H2Beta10.22；`apksigner` 证书 SHA-256 未变。

---

## 26H2Beta10.23（versionCode 38）

### 网络位置：SMB / SFTP / WebDAV

侧边栏新增「网络位置」分组，可保存多条连接，点开直接浏览远端目录，点文件下载到当前标签页所在目录（不可写时落 Download）。

- **SMB**（smbj 0.13.0）：SMB2/3，端口默认 445，路径填共享名，支持子目录起始。NTLM/Kerberos 认证由 BouncyCastle 提供算法。
- **SFTP**（sshj 0.38.0）：密码登录，端口默认 22，路径填登录后的起始目录。主机密钥用 PromiscuousVerifier，不做指纹校验。
- **WebDAV**（dav4jvm 3.0.2 + Ktor 3.5.1 CIO）：PROPFIND Depth:1 列目录，GET 流式下载；地址可填完整 URL（Nextcloud 常见 `/remote.php/dav/files/用户名`），Basic 认证。
- **凭据**（lazysodium 5.1.0 / libsodium）：密码不明文落盘。每条记录用 crypto_secretbox（XSalsa20-Poly1305，随机 24 字节 nonce）密封，32 字节主密钥由 Android Keystore 的 AES-256-GCM 再包一层。libsodium 的 .so 加载失败时自动退回 Keystore AES-GCM 直接加密，并仍在界面上标注当前后端。
- **存储**：书签写在 `files/network/places.json`，读写走 okio（FileSystem.SYSTEM）。

### 体积与兼容

APK 从 30,730,563 涨到 35,703,153 字节（+4.97 MB），主要来自 libsodium + JNA 的两种 ABI、BouncyCastle 与 Ktor。仍只带 armeabi-v7a / arm64-v8a。

### 尚未做

远端上传、远端删除/改名、在线打开预览都还没做，界面上没有放对应入口。SFTP 目前只支持密码登录，密钥登录未接。

---

## 26H2Beta10.24（versionCode 39）

### DEX：多 dex 容器、041 头、字符串替换、差异导出

- `core/rev/DexEdit.kt`：自写 dex 读取，头部解析不设版本白名单，035～041 都能列出类与字符串；容器（apk / zip / jar）内 `classes*.dex` 逐个统计版本、体积、类数、校验和。
- 字符串搜索替换只做等长改写：新串的 MUTF-8 长度必须与旧串一致，不一致的条目会被跳过并计数；改完自动重算 adler32 校验和与 SHA-1 签名，原文件留 `.bak`。
- 差异导出用 dexlib2（`DexFileFactory.writeDexFile`）：以 B 相对 A 的新增 / 方法变化类为集合，写出标准 `*-diff.dex`。dexlib2 只认到 039，041 会明确报错而不是产出坏文件。
- baksmali 2.5.2 用于“导出 smali”：把指定 dex 反汇编到缓存目录，返回生成文件数。
- Hex 编辑器补上替换：等长校验 + 备份 + 页内刷新。

### SQLite 编辑器

`core/SqliteOps.kt` + `ui/SqliteScreen.kt`：表/视图列表、分页浏览、单元格编辑、插入行、删除行、原始 SQL 面板、`PRAGMA integrity_check`。所有写入直接落库，没有只读降级；WITHOUT ROWID 表或视图会明确提示只能在 SQL 面板里删行。

用系统 `SQLiteDatabase` 打开目标文件而不是 AndroidX 的 OpenHelper：后者按传入版本触发 onCreate / onUpgrade，打开外部 db 时可能改动库版本。

### 文本编辑器

- 查找替换面板：上一个 / 下一个 / 替换 / 全部替换 / 区分大小写，命中时定位到对应行。
- 编辑器状态改为 `TextFieldValue`，查找才能驱动选区。
- 高亮新增 Lua：`--` 与 `--[[ ]]` 注释、`[[ ]]` 长字符串、Lua 关键字与常用库名，覆盖 FusionApp 2 / AndroLua 脚本。

### 未接入的库

apkscope 与 hdiffpatch 在 Maven Central / JitPack 都没有可解析的构件（检索结果为空），所以差异部分用 dexlib2 的结构化对比 + 差异 dex 导出实现，没有引入这两个库。

---

## 26H2Beta10.25（versionCode 40）

### 侧边栏固定文件夹

- 文件夹右键 / 长按菜单里的「固定到侧边栏」现在是真动作：路径写进 `explorer` 偏好，重启后仍在；已固定的项显示为「从侧边栏取消固定」。
- 侧边栏新增「已固定」分组，点击直接跳转，每行右侧 × 取消固定；固定项指向的目录被删或卷被拔出时点击会提示，不会跳进空白页。

### 回收站

- 删除改为先移入回收站：`files/recycle/<id>/payload` + `meta.properties`（原始路径、名称、类型、删除时间、体积）。同分区走 rename，跨分区（内部存储在 /storage/emulated，回收站在 /data）自动退回“复制 + 删除原文件”，复制成功但原文件删不掉时整条回滚并报错，不会留下半份数据。
- 侧边栏「工具 → 回收站」带条目计数，页面里可以单项还原、单项永久删除、整体清空。还原回原目录，同名冲突自动加「(还原 N)」后缀。
- 没有读权限的文件（例如受限制的 Android/data）复制不出来，会退回直接删除，结果提示里会把“因无读权限直接删除”的数量单独说出来。

---

## 26H2Beta10.26（versionCode 41）

### Minecraft Java 模组 jar 缩略图

- 只认 Fabric / NeoForge / Forge，Quilt、基岩版、`mcmod.info` 老格式一律按普通 jar 显示。
- 识别顺序固定：`fabric.mod.json`（必须带 `id`）→ `META-INF/neoforge.mods.toml` → `META-INF/mods.toml`，命中即停。Fabric 的 `icon` 支持字符串和「尺寸 → 路径」对象两种写法，对象取第一条；没有 `icon` 字段就直接用默认 jar 图标，不再往下试别的加载器。
- 只读这两个条目，不解压整个包；`LibArchive.readEntry` 走 libarchive 的条目流，读单个成员，配置文件上限 2 MB、图标 8 MB。
- 图标路径去掉前导 `/`，大小写严格匹配；只接受 PNG / JPEG，除扩展名外还校验文件头字节，损坏或伪装成图片的文本会被拒绝。
- 缓存 key = 绝对路径 + lastModified（位图缓存额外带目标像素），文件改动后自动失效；失败结果也缓存，滚动时不会反复打开同一个非模组 jar。
- 解码走 Coil（`coil-base` 2.7.0，ByteBuffer 数据源），并发上限 3，整个流程包在 `runCatching` 里，任何异常都只是回退默认图标，不弹窗。
- `McModInfo` 顺带带出 loader、mod id、name、version，`McModIcons.info(file)` 可在长按弹窗里直接取，不参与缩略图加载路径。
- 新增依赖：`kotlinx-serialization-json`（JSON）、`ktoml-core-jvm`（TOML）、`coil-base`（解码），未引入任何 Minecraft 专用库。

---

## 26H2Beta10.27（versionCode 42）

### 安装包安装（Ackpine）

- `.apk` 与拆分套装 `.apks` / `.apkm` / `.xapk` 统一走 Ackpine 的 PackageInstaller 会话，不再用 `ACTION_VIEW` 兜底，也不再 `setRequireUserAction(false)` 绕过系统确认。
- 套装按 zip 处理：只把其中 `*.apk` 解到 `cache/install/<名称-大小-时间>/`，base 与 split 一次性交给同一个会话，由系统校验签名和拆分完整性；obb、icon、info.json 不处理（xapk 的 obb 需要单独放到 Android/obb，本版不做）。
- 解压阶段进度按条目数铺到 0～45%，会话阶段用 Ackpine 的 `progress` Flow 铺到 50～100%，显示在 BusyState 上。
- 安装前检查 `canRequestPackageInstalls()`，未授权时直接打开「安装未知应用」设置页并给出提示，不假装开始安装。
- 失败按 Ackpine 的 `InstallFailure` 分类给出中文原因（拦截、签名冲突、空间不足、包无效、超时等），不再吞掉结果。
- 删除 `FileOps.installApk` 里原来那套 `setRequireUserAction(false)` 静默安装与 `legacyInstall` 兜底。

---

## 26H2Beta10.28（versionCode 43）

### 特殊安装包显示应用图标

- `.apks` / `.apkm` / `.xapk` 现在也读真实应用图标：按 base.apk → base-master.apk → 根目录非 config/split 的 apk → 任意 base 开头的顺序挑出 base，解到 `cache/apkicon/<名称-大小-时间>/` 后用 PackageManager 读图标。
- 图标缓存照旧按路径 + 修改时间，另加并发闸门（同时最多解两个包），滚动一屏 xapk 不会同时开十几个解压。
- 应用信息弹窗对套装不再显示“无法解析”，改成“拆分安装包（XAPK）”并给出名称，版本行显示 —，安装按钮仍然可用。

### 更多文件格式

- 安装包：补上 `.apkm`，与 `.apks` / `.xapk` 一起标成拆分安装包；`.aab` / `.ipa` 归到压缩包（可浏览，但不能直接安装）。
- 文档与文本：补 `.nfo`、`.diff`、`.patch`、`.tex`、`.bib`、`.rst`、`.adoc`、`.org`、`.plist`、`.reg`、`.desktop`。
- 代码：补 `.jsonc` / `.json5` / `.jsonl`、`.xaml`、`.smali`、GLSL/HLSL/WGSL 着色器、`.tf` / `.hcl`、`.nix`、`.bzl`、`.ino`、`.pas` / `.d` / `.vala` / `.hx` / `.elm` / `.ml` / `.f90` 等。
- 媒体：视频补 `.mpg` / `.mpeg` / `.m1v` / `.m2v` / `.ivf` / `.h264` / `.h265` / `.av1` / `.m3u8`；音频补 `.mka` / `.ac3` / `.dts` / `.caf` / `.m4r` / `.voc` / `.au`。
- 图片：补 `.qoi` / `.bpg` / `.sgi` / `.emf` / `.wmf` / `.icns` / `.xpm` / `.pfm` / `.dpx`。
- 压缩包：补 `.ar` / `.z` / `.lzop` / `.ace` / `.alz` / `.pak` / `.squashfs` / `.whl` / `.egg` / `.nupkg` / `.vsix` / `.udf` / 分卷 `.001`，并把 `.tar.gz`、`.tar.bz2`、`.tar.xz`、`.tar.zst` 这类复合后缀按实际容器命名。
- 电子书补 `.lit` / `.pdb` / `.kfx`；磁盘映像补 `.esd` / `.swm` / `.ova` / `.ovf` / `.cue` / `.ccd`；三维模型补 `.usdz` / `.usd` / `.x3d` / `.wrl`；数据库补 `.duckdb` / `.mdbx` / `.lmdb`；字幕补 `.sup` / `.smi` / `.lrc` / `.ttml`；证书补 `.p7b` / `.csr` / `.kdbx`。
- 新增“数据文件”一类：`.parquet` / `.avro` / `.orc` / `.h5` / `.npy` / `.pcap` / `.obb` 等，MIME 同步补齐。

---

## 26H2Beta10.29（versionCode 44）

### 内置视频播放器

- 双击视频不再跳外部应用，直接用 ExoPlayer 播放，全屏自定义控制条，单击画面显示 / 隐藏。
- 进度条可拖动：拖动时冻结跟随，松手才真正 seek；时间标签实时显示当前位置与总时长。
- 底部倍速 0.5× / 0.75× / 1× / 1.25× / 1.5× / 2×，当前档位高亮。
- 声音开关：静音按钮把播放器音量切到 0，再点恢复；音频焦点交给 ExoPlayer 默认策略。
- 播放失败（编码不支持、文件损坏）显示原因，并给「用其他应用打开」与「关闭」两个出口。

### 内置音频播放器

- 双击音频进独立播放页：封面占位、文件名、类型与体积、进度条、当前 / 总时长。
- 进度条可拖动，`-15 秒` / `+15 秒` 两个跳转按钮，中间大号播放 / 暂停。
- 同样带错误提示与外部打开出口。

两处播放器都在页面销毁时 `release()` 播放器，不会留下后台占用。右键菜单和「打开方式」里也补了内置播放器入口。


---

## 26H2Beta10.30（versionCode 45）

### 修复：.apks / .apkm / .xapk 安装进度不动、装不上

- 根因一：`BusyState` 的 `message` / `progress` 是普通 `var`，不是 Compose 状态，后台线程改了也不触发重组——进度条永远停在初始值、文案永远「请稍候…」，看起来就是卡死。已改为 `mutableStateOf`，并把回调统一 post 回主线程。
- 根因二：套装解压走 libarchive 且只在每个条目开始前报一次进度，单个大 base.apk 解压期间进度长时间不动；条目写不全时还会把半截 APK 交给系统。改为 `java.util.zip` 单遍流式解压，按字节累加进度（1% 粒度），写完逐个核对长度，短了直接删除并报出具体条目。
- 解压后先做本地校验：base APK 必须存在且能被 `PackageManager` 解析，否则直接给「找不到 base APK / base APK 无法解析」，不再把注定失败的任务丢给系统会话。
- 等系统确认期间补一条平滑推进的占位进度（真实进度回调优先），不会再出现进度条钉死。
- 失败原因改为可读文本：安装包损坏、条目丢失、解压不完整、系统无安装界面、签名冲突等分别提示。

### 修复：3D 模型预览黑屏、卡死、闪退

- 彻底移除 Filament / SceneView 渲染链（`io.github.sceneview:sceneview` 依赖一并删除，主包体积同步下降）。原生引擎初始化、gltfio 线程归属、厂商驱动兼容任何一处出问题都会黑屏或原生崩溃，且无法 try-catch。
- 新增 `core/model3d/ModelMeshLoader.kt`：纯 Kotlin 解析 glTF / GLB，支持 GLB 内嵌 BIN、`.gltf` + data: URI、`.gltf` + 同目录 `.bin`，支撑 TRIANGLES / STRIP / FAN，按节点矩阵烘焙世界坐标，忽略蒙皮与动画。
- 渲染改为软件光栅化：三角面投影后用 `Canvas.drawVertices` 画在硬件加速画布上，朗伯着色 + 画家算法排序。超过 26000 面自动等距抽样，原始面数在标题栏标注。
- 交互：单指拖动旋转、双指缩放、双击或右下按钮复位视角；加载失败给「交给外部应用」出口。
- 附带单测 `ModelMeshTest`：立方体 GLB、内嵌 data URI 的文本 glTF、损坏文件三种用例，验证面数、归一化边界与静默失败。

---

## 26H2Beta10.31（versionCode 46）

### 新增：内置 I18N（简体中文 / 繁體中文 / English / 日本語 / Русский）

- 新增 `core/i18n/`：`Lang` 按系统区域判定语言（`zh-TW / zh-HK / zh-MO / Hant` 走繁体，其余 zh 走简体，ja / ru 各自独立，未覆盖语言回落英文），`L.t()` 用「中文原文即键」查五语字典，缺条目时原样返回中文，不会出现空串或键名。
- `MainActivity` 在 `onCreate` 与 `onConfigurationChanged` 两处同步语言，系统切换语言后无需重启进程；Manifest 注册 `android:localeConfig`，Android 13+ 的「设置 → 应用 → 语言」能单独指定。
- 已接入界面：标签栏、命令栏、地址栏、导航窗格、右键 / 更多 / 新建 / 排序 / 查看菜单、设置对话框、搜索结果条、下载器全部文案与应用信息页标题。
- 其余深度页面（编辑器、终端、MCP、插件、压缩包管理等）仍在逐页替换，未替换处继续显示中文——这里不假装全量完成。

### 变更：导出已安装应用时，拆分应用导出为 .apks

- 之前带 split 的应用会把 `base.apk` + 各 split 摊在一个新建文件夹里；现在直接写成一个 `.apks`（本质是 zip，条目为 `base.apk` + 原始 split 名），进度按写入字节累加，导出后可直接用 FE 重新安装。
- 单 APK 应用行为不变，仍是 `.apk` 文件；详情页按钮在拆分应用上显示「提取为 APKS」。

### 重写：搜索

- 新增 `core/FastSearch.kt`：目录队列 + 3～8 个并行 worker（按 CPU 核数），IO 等待互相重叠；目录项先用 `File.list()` 取名字，只有命中项才 stat 构造 `FileEntry`，非命中项不再为 size / mtime 付 syscall。
- 结果分批回传（约 160 ms 一批，最多 60 批），列表边搜边出，不再等整棵树走完；搜索中在列表顶部显示「搜索：关键词 · 正在搜索…」，结束后显示结果数。
- 新增搜索范围切换（地址栏右侧存储图标）：默认「仅当前文件夹」，点一下切到「全盘搜索」，根为内部存储 + 所有可读挂载卷；范围写入 pref，下次启动保持。
- 用 `seenDirs` 集合防符号链接成环；结果上限 2000 条，避免全盘命中海量文件时列表被拖死。

### 新增：内置多线程下载器

- `core/net/MultiThreadDownloader.kt`：HTTP Range 分段，每段独立记录已下载偏移，用 `FileChannel.write(buffer, position)` 定位写，多线程写同一文件不互相覆盖。
- 先 HEAD 探测（被拒则用 `Range: bytes=0-0` 回退），读 `Content-Length` / `Content-Range` / `Accept-Ranges` / `Content-Disposition` 决定文件名、总长度与是否可分段；服务器不支持 Range 或长度未知时自动降为单流下载，界面显示 1 线程，不假装在分段。
- 线程数 1～100 可调（设置页预设 1/8/16/32/64/100，也可直接输入），默认 8；实际线程数取 `min(请求值, 64)`，避免一次性开满触发服务器拒绝。
- 支持暂停 / 继续（保留分段偏移，断点续传）/ 取消（删除 `.part`）/ 失败重试；数据先写 `<name>.part`，全部字节数与 `Content-Length` 一致才改名成正式文件，长度不符直接判失败。
- 下载页实时显示 `已用/设定 线程 · 百分比 · 已下载/总大小 · 速度`，速度每 500 ms 采样一次；顶部有「全部暂停 / 全部继续 / 新建下载」。
- 两个入口：右上角「…」→「多线程下载器」或「下载」；键盘按 `M` 直接打开下载页（`onKeyEvent` 挂在根布局，文本框会先消费字母键，打字时不会误触）。
- 新建下载流程：填 URL → 「分析」得到文件名 / 大小 / 是否支持断点续传 → 确认后才入队，不在分析阶段就偷偷开下。
- HTML 提交：MCP 服务器新增 `POST /download`（表单 `token`/`url`/`threads`，也接受 JSON 与 GET 查询串），提交即入队；示例页面在 `docs/download-form.html`。

---

## 26H2Beta11.1（versionCode 47）

### 变更：五种语言覆盖到全应用，不再有中文残留

- 翻译改在渲染层完成：新增 `ui/LText.kt`，与 `material3.Text` 参数完全一致的包装，内部先过 `L.t()` 再交给原生 `Text`；app 内 29 个文件的 `Text` 导入统一换成 `LText`。fluent-ui 是独立模块、不能反向依赖 app 字典，因此新增 `fluent/FluentI18n.kt`（`FText` + 可注入 translator），`MainActivity` 启动时把 `L.t()` 注入进去，按钮、菜单项、对话框标题、输入框占位符一并跟着切。逐调用点包 `L.t()` 需要改两千多处、且极易漏，这条路直接放弃。
- 字典覆盖全部源码中文文案：静态文案 1286 条精确匹配，带插值的 376 条抽成模板。模板在构建期把 `${...}` / `$name` 换成捕获组，运行期 `matchEntire` 后把捕获到的值回填到译文里的 `{0}`、`{1}`，所以「已替换 3 处」「会话完成：/sdcard/x」这类拼接文案同样跟着语言变，而不是卡在中文。
- 两条兜底都保留：只有含中文的字符串才去试模板，文件名、路径、URL、包名不会被误译；两种匹配都没命中就原样返回中文，不会出现空串或键名。
- 语言判定与切换：`zh-TW / zh-HK / zh-MO / Hant` 走繁體，其余 zh 走简体，`ja` / `ru` 独立，未覆盖语言回落英文；`localeConfig` 已注册，Android 13+ 可在「设置 → 应用 → 语言」单独指定，系统语言变化时 Activity 重建并重新装载。
- 繁体用 OpenCC `s2twp` 做词汇级转换（「檔案」「資料夾」「設定」而不是机械转字形）；英 / 日 / 俄文由离线翻译模型生成后，再用约 350 条术语表人工覆盖高频界面词（取消 / 回收站 / 剪贴板 / 线程 / 压缩包 / 侧边栏等），避免机翻把「下载线程数」译成「トレードをダウンロード」这类硬伤。
- 性能：字典按 140 条一片切成 10 个 object，避开单个 `<clinit>` 超过 64KB 的 JVM 限制；全部表都是 `by lazy`，简体中文环境一个字节都不加载，正则也是首次用到才编译；`L.t` 带 1024 条 LRU 缓存，模板按前三字符分桶，滚动列表不会反复全文匹配。
- 新增 `I18nTest`：精确命中、模板回填、简体直通、文件名不误译、五列均有译文，共 4 个用例。
- 版本号改为 `26H2Beta11.1`（versionCode 47）。

---

## 26H2Beta11.2（versionCode 48）

### 修复

- **竖屏下载页按钮被裁**：顶栏「全部暂停 / 全部继续 / 新建下载」在竖屏放不下，改成按可用宽度切图标按钮，线程预设 1/8/16/32/64/100 改横向滚动，不再被挤出屏幕。
- **新建下载任务闪退**：同步段整体加兜底——入队 `add` 的异常捕获后转为 Failed 状态、协程兜底从 `Exception` 扩到 `Throwable`、`URLDecoder` 失败回退原始串、预分配 `setLength` 加 64GB 上限、确认按钮加防重复提交。
- **窄屏地址栏被压成只剩图标**：地址栏改两行（上一行导航按钮 + 面包屑、下一行刷新 + 搜索框），宽屏仍单行。（此布局在 11.3 被推翻，改回单行等宽方案。）

### 变更

- **删除搜索范围开关**：不再让用户在「仅当前目录 / 全盘」之间切，搜索恒递归当前目录；在虚拟位置（此电脑 / 最近使用等）搜索时根取全部可读存储卷。
- **动效第一版统一**：新增 `PageSlide` 页面滑入淡出、菜单 96% 缩放淡入、列表 `animateItem` 增删位移。
- **菜单图标化**：新增 `ui/MenuIcons.kt`，按关键词给 150 余条菜单项匹配图标，子菜单递归处理。纯文字菜单看着生硬的问题就此解决。

---

## 26H2Beta11.3（versionCode 49）

### 变更：地址栏回单行 + 长按展开完整路径

- 地址栏重写为单行：后退 / 前进 / 向上 / 刷新（窄屏 28dp）+ `AddressField(weight(1f))` + 搜索框（84 / 112 / 180 / 240dp 四档按屏宽），面包屑横向滑动保留。
- 长按地址栏、面包屑或这条栏的空白处，在顶部展开完整路径面板（新增 `ui/AddressPathPanel.kt`）：遮罩 + 等宽可滚路径，`heightIn(max = 55% 屏高)`，带「复制路径」与「关闭」；面板按 `onGloballyPositioned` 实测的地址栏高度贴下沿出现，退出时保留组合以播完动画。
- `ExplorerState` 新增 `addressExpanded`。

### 变更：动画全面 spring 化

- 菜单与路径面板改为 `spring(DampingRatioMediumBouncy)` 缩放淡入，`PageSlide` 位移改用 `spring(0.78f)`，去掉线性插值的生硬感。
- 新建 `core/i18n/I18nExtras.kt` 补「完整路径」等五语文案，并入 `I18nStrings`。

---

## 26H2Beta11.4（versionCode 50）

### 新增：下载任务窗口化

- 新增 `ui/AdaptiveWindow.kt`：竖屏从底部托起、横屏居中浮窗，关掉系统 dim，退出时用 `Animatable` 播完动画再卸载，不再「啪」地消失。
- `ui/DownloadScreen.kt` 重写为 `DownloadTaskWindow` + `NewDownloadDialog`：去掉弹窗内嵌套 `verticalScroll`（layout 阶段异常 `try-catch` 拦不住），创建流程移进 IO 协程双向兜底。

### 变更：动画按横竖屏分两套

- `Animations.kt` 重写：`PageSlide`、`DrawerSlide`、`staggerIn` 各出横屏与竖屏两套参数，横屏位移大、竖屏位移小，避免竖屏上「飞得太远」。
- `fluent-ui` 的 `FluentControls` 增加 `pressScale` 与进度条 spring。

### 变更：播放器倍速改图标按钮

- 新增 `SpeedIcons.kt`，用速度条 + 七段数码管矢量绘制倍速数字；`MediaPlayerScreen` 由一排文字按钮改为小按钮展开图标条。

### 其他

- `MainActivity` 增加崩溃记录：未捕获异常写 `files/last_crash.txt`，方便无 adb 时定位。

---

## 26H2Beta11.5（versionCode 51）

### 变更：搜索跨卷分区并行

- 搜索按存储卷分区并行：每个可读卷一组 worker，卷内再并行遍历，跨卷不再排队等前一个卷走完。
- 地址栏各按钮改等宽，窄屏不再出现「后退按钮被压成一条缝」。

### 变更：动效收敛

- 统一各处的时长与阻尼，页面切换、菜单、抽屉用同一组参数，不再一个快一个慢。
- 菜单与对话框阴影改为自绘 `softShadow`（`Modifier.layout` 内缩再还原），想让阴影比平台 `.shadow` 更贴近 Windows 11 的软阴影。（该自绘实现只收缩了 `max` 没收缩 `min`，成为 11.6 长按必崩的根因，见 11.6 一节。）

---

## 26H2Beta11.6（versionCode 52）

### 修复：长按文件 / 文件夹必崩

- 根因是 11.5 把菜单与对话框的阴影改成自绘：`softShadow` 用 `Modifier.layout` 把布局约束按高度内缩后再还原，但只改了 `maxWidth / maxHeight`，没同步收紧 `minWidth / minHeight`。菜单面板外层是 `.width(288.dp)` 这种精确约束（min == max），内缩后变成 `minWidth 288 > maxWidth 约 276`，Compose 在布局阶段直接抛 `IllegalArgumentException`，而且发生在测量 / 布局而不是业务代码里，`try-catch` 拦不住——所以长按必闪退。
- 已删除该自绘阴影，`FluentMenu`、地址路径面板、浮动窗口全部恢复平台 `.shadow(elevation, shape, clip)`。顺带确认 `pressScale` 阻尼仍是 1.0，不再有回弹过冲。

### 修复：解压后只有一个空文件夹，里面什么都没有

- 两个独立问题叠在一起。
- 一是条目路径没归一化：Windows 工具写的 ZIP 条目名常是 `dir\file.txt`、带前导 `/`、带 `C:` 盘符或 `./` 前缀。直接 `File(destination, rawName)` 会造出 `dir\file.txt` 这类怪名，带盘符或绝对路径的还会被判成越界，全部 `continue` 跳过。
- 二是跳过之后仍然返回成功：`extractZip` 结尾是 `written == 0 && corrupt == 0 -> OperationResult(true, "压缩包内没有文件")`，界面照常提示「已解压到 xxx」，用户看到的自然是一个空文件夹。
- 现在新增 `core/ArchivePaths.kt`：`normalizeEntryPath()` 统一反斜杠、去前导斜杠、去盘符、丢空段与 `.`、`..` 回退一级且越界返回 null；ZIP / 7Z / TAR 三条 JDK 路径与 libarchive 的 `list / readEntry / extract` 全部接入，`onlyEntry` 比较也走归一化。
- 返回语义改成诚实报告：一个条目都没读到、全部被跳过、写入不完整一律 `success = false` 并带上条目数，不再谎报成功；部分跳过则在提示里写明「已解出 N 个文件，M 个路径异常被跳过」。
- 目标文件系统不接受的名字（FAT/exFAT 的 `: * ? " < > |`）首次创建失败时，用清理过的名字重试一次，不再因为一个字符丢整条。
- JDK 一条都没写出来时先换 zip4j 重解，它对 Zip64、奇葩编码、坏中央目录更宽容；zip4j 也要求回查落盘文件数，避免它静默丢弃 `../` 条目却返回成功。最后仍以 libarchive 兜底。
- 新增 `ArchiveExtractTest` 6 例：普通 ZIP、前导斜杠、反斜杠 + `./`、盘符前缀、`../` 穿越、全部条目被跳过必须报失败。修复前反斜杠与盘符两例失败，现在 6 例全绿。

---

## 26H2Beta11.7（versionCode 53）

### 搜索结果的呈现按 Windows 11 资源管理器重做（只动搜索，不动文件夹视图）

- **详情表新增「文件夹」列**：搜索结果不再只给文件名，最后一列显示命中项所在的子目录（相对搜索范围，如 `Download/2024`）。宽屏单独成列，手机竖屏退让成文件名下面的一行小字，和 Windows 窄窗口的处理一致。
- **默认按相关性排序**：新增 `SortBy.Relevance`，与 Windows 搜索的 `System.Search.Rank` 对应——名称完全命中 > 前缀命中 > 名称包含 > 仅路径包含，短名优先、词边界命中加分。排序菜单在搜索态多出「相关性」一项，回到文件夹视图时不出现。
- **搜索结果不再文件夹置顶**：Windows 的搜索结果按所选列混排，文件夹和文件一起排；文件夹视图仍保持置顶，两套排序互不影响（`searchSort` 独立于 `sort`，不写进偏好设置）。
- **顶部搜索条按 Win11 布局**：第一行「放大镜 + 搜索结果 · <范围> + 结果计数 + 关闭」，第二行 Refine 筛选条——类型（文件夹 / 文档 / 图片 / 音频 / 视频 / 压缩包）、修改日期（今天 / 本周 / 本月）、大小（小于 1 MB / 1–100 MB / 大于 100 MB），三个维度可叠加，选中后 chip 变强调色，旁边出现「清除筛选」。
- **地址栏搜索态显示「搜索结果 · 目录」**：不再继续铺满面包屑，点它回到该目录并结束搜索，和 Windows 点面包屑的行为一致。
- **空结果文案分开**：一条都没搜到是「没有与搜索匹配的项目 / 请检查拼写，或尝试其他关键词」，有结果但被 Refine 筛空是「没有符合筛选条件的项目」。
- 状态栏在搜索态改为「N 个项目」，和 Windows 的状态栏口径一致；文件夹视图仍是原来的「N 个项目」。
- 新增 `SearchResultsTest` 7 例：相关性优先级、路径命中降权、搜索结果文件夹混排、相关性排序首位、类型筛选、日期筛选、大小筛选（文件夹不参与大小筛选）。

---

## 26H2Beta11.8（versionCode 54）

### 终端：多会话、root 会话、彩色输出、脚本入口、私有目录

- **多会话**：终端原来只维护一个 `TermSession`，现在是一个会话列表 + 活动会话。标签条可以切换、单独关闭、`+` 新建；每个会话一条独立 PTY，切回来时按 512KB 历史上限整段回放，窗口内容不丢。
- **root 会话**：`su` 存在且已授权时，标签条的「新建 root 会话」直接 exec `su`（不是 `sh -c su`），拿到 uid=0 的 shell，`cd /data`、改系统文件都能做。su 常把环境清空，所以起来之后会重铺 `HOME / ENV / HISTFILE / PATH / TMPDIR / TERM_SCRIPTS` 并 source rc，再切到打开终端时的目录。标题栏有 ROOT 标记，底部快捷行也有提示。
- **彩色输出**：之前全是白色，是因为 Android 的 `sh` 默认没有提示符颜色、`ls` 也不带颜色。现在会话启动就读 `$HOME/.mkshrc`：提示符用 256 色（普通会话蓝/青，root 会话红），`ls`/`grep`/`egrep` 包了一层带 `--color=auto` 的函数，老版本 toybox 不支持时静默降级回无色，不会变成一条报错；同时导出 `LS_COLORS`，目录、可执行、压缩包、图片、音视频各有颜色。
- **别名 / 历史 / Tab 补全 / bashrc**：rc 里给了 `ll / la / l / .. / ... / cls / md / rd / df / du / ip / ps / home / scripts / path` 这些别名，`HISTFILE=$HOME/.sh_history`、`HISTSIZE=2000` 落盘，`bind '^I'=complete` 打开 Tab 补全。ENV 在 PTY 环境变量里就传进去了，所以是真正的「登录即生效」，不是每次手敲 source。
- **右键「在终端中运行」**：长按 `.sh / .bash / .zsh / .ksh / .ash` 文件，菜单多一项「在终端中运行」，点它新开一个会话、cd 到脚本所在目录再 `sh '<脚本>'`。路径按 POSIX 单引号转义（`'` → `'\''`），带空格或引号的目录不会把命令截断。
- **工具栏改全图标并防溢出**：组件 / 字号− / 字号+ / 粘贴 / 复制 / 清屏 / 重启 / 更多，全部换成图标按钮；用 `BoxWithConstraints` 判断宽度，窄屏只留最常用的四个，其余进「更多」菜单，任何屏幕宽度都不会有按钮被挤出屏幕外。
- **终端私有目录**：从原来和别的功能共用的 `files/home` 改成 `files/terminal`，下面 `home/`（`$HOME`、rc、历史、`bin`、`opt/<组件>/bin`）、`scripts/`（`$TERM_SCRIPTS`）、`tmp/`（`$TMPDIR`）。老版本的 `files/home` 会在首次启动时整棵搬进来，已装的组件不丢；「更多 → 打开终端目录」直接跳到这个目录。
- 新增 `TermCommandsTest` 5 例：普通路径引号、路径内含单引号、cd/runScript 拼装、脚本后缀识别（含 `.sh` 本身不算）、root 初始化串包含 HOME/ENV/cd。

---

## 26H2Beta11.9（versionCode 55）

### 终端：按 Termux 的源码把 PTY 和交互补齐

这一版没有加新页面，全部在既有终端上做「成熟作品才有的细节」。做法是读 Termux 的 `termux.c`、`TerminalSession.java`、`AndroidShellEnvironment.java`、`ExtraKeysView/SpecialButtonState` 之后，按 FE 自己的栈（Kotlin + 自研 PTY 桥 + xterm.js）重新落地，没有搬它的代码结构 —— Termux 那套 `$PREFIX` 自带 bash/coreutils 的 bootstrap 体系 FE 不做，也不该做。

- **主端行规程**：打开 PTY 主端后就设 `IUTF8`、清掉 `IXON/IXOFF`。前者的作用是退格和擦除按字符算，中文删掉是一整个字而不是半个字节；后者是修一个很隐蔽的坑 —— 软流控打开时在终端里敲 Ctrl+S 会被内核当成 XOFF，画面从此不动，Ctrl+Q 之前根本看不出发生了什么，以前只能靠「重启会话」救。
- **子进程信号掩码**：Java 进程会屏蔽一批信号，fork 出来的 shell 会把这张掩码整张继承下去，导致 Ctrl+C 在某些机型上没反应、`SIGWINCH` 收不到。现在子进程第一件事是 `sigprocmask` 全部解除屏蔽。
- **fd 不泄漏**：`dup2` 到 0/1/2 之后遍历 `/proc/self/fd`，把 >2 的句柄全部关掉。以前应用自己的 log 管道、数据库、socket 都会漏进 shell 和它启动的每个子进程，既占句柄也可能让输出重定向写错地方。
- **启动失败可见**：`chdir` / `exec` 失败不再是静默 `_exit(125/127)` 留给用户一个黑屏，而是把 `chdir("…") 失败：No such file or directory` 这样的原文打到终端里。目录没了也照样把 shell 起在默认目录，不直接退出。
- **系统环境变量继承**：`execve` 传的是完整 envp，父进程环境不会自动带上，所以 `ANDROID_ROOT / ANDROID_DATA / ANDROID_STORAGE / ANDROID_RUNTIME_ROOT / EXTERNAL_STORAGE / BOOTCLASSPATH / DEX2OATBOOTCLASSPATH` 这些从应用进程显式抄进 shell，另加 `COLORTERM=truecolor`。以前在终端里跑依赖 `$EXTERNAL_STORAGE`、`app_process` 的脚本会莫名其妙失败，原因就是这个。
- **实时工作目录**：每 1.2 秒读一次 `/proc/<pid>/cwd`，用户敲 `cd` 之后标题栏路径和会话标签名会跟着变（root 会话读不到时静默退回启动目录，不报错）。以前标签永远停在打开终端时的那个目录。
- **两行快捷键盘**：从一行横向滚动改成两行八列常驻 —— 上行 `Esc / Tab / Ctrl / Alt / ← ↑ ↓ →`，下行 `/ - | ~ / Home / End / PgUp / PgDn`。窄屏也不用滑动找键。
- **粘滞 Ctrl / Alt**：手机上没法同时按住两个键，所以 Ctrl/Alt 点一下是「等下一个字符」，长按锁定（键帽显示 `Ctrl·锁`），再点取消。转换在 xterm.js 侧做：`Ctrl + c` → `^C`、`Ctrl + [` → ESC 本身、`Alt + 字母` → ESC 前缀，转义序列（方向键）原样放行不参与转换。这套状态机和 Termux 的 `SpecialButtonState`（active / locked）是同一个思路。
- **方向键 / 翻页键连发**：按住 450ms 后开始每 70ms 重复一次，翻很长的命令历史不用点几十下。
- **退出提示说人话**：按退出码区分正常退出和被信号终止，`137` 显示成「进程被 SIGKILL 终止（137）」，不再是一个光秃秃的数字。
- 新增 `TermSessionExitTest` 4 例：正常退出码、SIGKILL/SIGINT/SIGTERM 命名、未知信号回退数字、负值视为未知。

---

## 26H2Beta11.10（versionCode 56）

### Python 模块：可选下载，不是内置运行时

主 APK 里没有 Python 本体、标准库、pip 和任何 `.so`，只有管理界面和终端垫片。运行包由 `tools/python/build_python_android.sh` 用 NDK 28.2 交叉编译 CPython 3.11.9 产出，放在模块仓库，用户点了「下载」才落到 `files/terminal/opt/python/`。不做内置内核、不做 proot、不装完整发行版，也不把 Termux 的 Python 当作 FE 能用 —— 两者的数据目录、动态链接器和 prefix 都不一样。

- **入口**：设置 → Python 模块，终端标题栏的 Python 状态胶囊，终端「更多 → Python 模块」，以及终端「组件」面板顶部卡片。四处指向同一个面板，显示版本、构建号、压缩包大小、解压后占用、更新时间、许可证（PSF-2.0）、最低系统版本、设备 ABI、可用运行包和校验方式。
- **14 态状态机**：未安装 / 待确认 / 下载中 / 暂停 / 校验中 / 解压中 / 配置中 / 验证中 / 已安装 / 需要更新 / 下载失败 / 校验失败 / 安装失败 / 验证失败。非法状态转移直接抛错，不是靠界面按钮能不能点来兜住。安装前必须点是「确认下载」，没有后台静默安装。
- **完整流水线**：空间预检（压缩包 + 解压后 ×1.2）→ 断点续传下载（Range，服务器返回 200 就从头来，400ms 刷新速度与百分比）→ 文件大小核对 → SHA-256 核对 → 解压到 `runtime.new` → 设可执行位并写构建快照 → 换入 `runtime`（旧版留一份 `runtime.old`）→ 六项实际运行验证。任何一步失败都回滚到旧版本，并把失败项原文留在面板上。
- **六项验证，全部要真跑**：`--version` 必须含 `Python 3.11`、`sum(range(1,101))` 必须等于 5050、导入 `sys os json re ssl hashlib zipfile random` 后打印 `stdlib-ok`、`sys.prefix` 与 `sys.path` 必须落在模块目录、`sys.exit(7)` 的退出码必须是 7、中文 `print` 输出必须是 `中文测试通过`。文件存在不算可用，验证没过就是「验证失败」。
- **Android 10+ 的 W^X**：targetSdk 36 的设备禁止执行应用数据目录里的二进制。策略是三级 —— 先直接 exec（Android 9 这类 API ≤ 28 可用）；被拒（EACCES / Permission denied / 126 / 127）且机器有 su 时改走 `su -c`；两条都不行就照实返回失败，模块停在「验证失败」，界面红字写明是系统拒绝执行而不是安装坏了。不把 Android 9 上的成功写成全机型支持。
- **ABI 分明**：清单里每个 ABI 一个运行包，按 `Build.SUPPORTED_ABIS` 顺序挑第一个有产物的；没有对应产物就直接显示「当前 ABI 无运行包，不可安装」，不给出一个装上也跑不起来的按钮。
- **终端垫片**：`$HOME/bin` 下 `python / python3 / pip / pip3` 四个脚本，安装和删除时重写，里面写死当前安装路径。未安装时敲 `python` 只输出「Python 模块未安装」和下载入口并以 127 退出；装了但被系统拒绝时输出 W^X 说明加最后两行诊断；正常时设好 `PYTHONHOME / PYTHONPATH / LD_LIBRARY_PATH / TMPDIR / HOME / LANG / PYTHONIOENCODING / PYTHONDONTWRITEBYTECODE` 再执行，透传全部参数和退出码，运行期间写 `var/running` 供标题栏显示「FE Python 运行中」。
- **解压安全**：条目名去掉 `python/` 前缀后，绝对路径、盘符、`..`、`python//etc/...` 一律整包拒绝，canonical 路径必须在目标目录内；解完还要检查 `bin/python3.11` 与 `lib/python3.11/os.py` 都在，否则当损坏包处理，不留一个「解压成功但是空文件夹」的结果。
- **基础库只列验证过的**：pip 24.3.1、requests 2.32.3、beautifulsoup4 4.12.3、python-dateutil 2.9.0.post0、pytz 2024.2、six 1.16.0、tabulate 0.9.0、tqdm 4.67.1，全是纯 Python，随运行包一起放进 `site-packages`。lxml 因为要 libxml2/libxslt，标为未验证；NumPy / Pillow / OpenCV / Cryptography 和需要编译工具链、系统服务、root、完整 Linux 的包明确写在「不支持」里。
- **构建脚本的坑都写在脚本注释里**：OpenSSL 不能带 `no-docs`；必须把 NDK 的 `bin` 放进 PATH 让 `which clang` 命中 unified toolchain；`--enable-shared` 时 clang 不会自动加 `-fPIC`，必须显式给，否则 `libpython3.11.so` 链接阶段报 `recompile with -fPIC`；交叉编译要 `--with-build-python` 指一个同版本宿主解释器。
- 新增 `PythonModuleLogicTest` 11 例、`PythonArchiveAndShimTest` 5 例：状态机正常流转 / 暂停继续 / 失败可重试 / 非法转移抛错、清单解析与 sha256 归一、ABI 顺延选择、路径越界拒绝、运行包结构自检、四个垫片脚本的关键行。

---

## 26H2Beta11.11（versionCode 57）

### 修复：Python 模块一装就报「压缩包内条目路径非法：python/」

原因是解压时把「运行包根目录条目」和「非法路径」当成了同一种情况。`zip -r` 会把 `python/`、`python/bin/` 这些目录条目一并写进包，`python/` 去掉外层前缀后是空串，旧代码直接抛异常，于是 17.6 MB 下完、校验过了，倒在第一步解压上。面板里那句「条目路径非法：python/」就是它。

- 目录条目现在先判 `isRootEntry()`（`python` / `python/` / `.` / `./` / 空名）直接跳过，只有真正的越界名才整包拒绝。
- `"python//etc/shadow"` 这种去掉一层前缀后仍是绝对路径的，补上二次判断，照样拒绝 —— 修 bug 没有把安全检查放松。
- 解压逻辑从 `PythonModule` 的私有方法搬进 `PythonArchive.extract()`，不带 Android 依赖，测试可以直接拿真 zip 跑：目录条目、嵌套目录、越界条目、缺 `lib/python3.11` 四种情况都覆盖。
- 用真实运行包反查过一遍：2159 个条目、1 个根目录条目跳过、1995 个文件、0 个被拒。以前那种「解压成功但是空文件夹」的结构错误，现在会明确报出缺哪一项。

---

## 26H2Beta11.12（versionCode 58）

### 插件开发指南进应用：按钮点了没反应的问题顺手一起修掉

原来那个按钮只往提示栏写了一句「说明见仓库 docs/plugin-dev-guide.txt」——在手机上没有仓库，等于点了没反应。

- **按钮真的能开了**：插件管理页的「插件开发指南」现在打开应用内阅读器，整屏、可返回，返回键先关阅读器不会一路退到上级目录。
- **内容来源于原来那份 txt**：`tools/docs/build_plugin_guide.py` 把 `FE插件开发指南.txt` 转成 `assets/docs/plugin-guide.md`，第 0~16 章加引言、外加附录 A / B 两个独立章节，一字未删——转完对过汉字数，9705 对 9705，缺 0。
- **不是把 80 列文本塞进手机**：ASCII 框线表全部转成真表格，缩进代码识别成代码块并标语言（java / js / shell / text），章节 `第 N 章`、小节 `N.M` 拆成两级标题，`fun xxx(...)` 这类接口签名单独提成小标题，第 7 章因此可以直接当目录翻。
- **目录分六类**：起步（0~2）、插件包与清单（3~4）、能力与接口（5~9）、进阶与排错（10~14）、Ultraf 脚本（15）、版本变化与附录（16）。目录里能搜章名和小节名，例如 `manifest`、`排错`、`runtime`。
- **按读小说的节奏排版**：正文 15.5sp、行高 1.75，顶栏有字号加减（0.85×~1.5×，会记住），窗口宽度自适应，代码卡等宽字体、可横向滑动、右上角一键复制，表格在窄屏三列以上可横向滚动。
- **读到哪里记到哪里**：当前章和字号存在设置里，下次点开接着上次那章。
- 新增 `PluginGuideParseTest` 2 例：解析小样例（标题 / 小节 / 列表 / 步骤 / 代码 / 表格 / 三级标题）与真实资源（18 个章节、编号连续、第 7 章有 `fun` 签名标题、第 11 章症状表 ≥8 行、正文里没有残留的围栏和框线字符）。

---

## 26H2Beta11.13（versionCode 59）

- 修「插件开发指南」点了没反应：不是按钮没接线，是阅读器画在了插件管理页下面——`PageSlide(pluginManagerOpen)` 在组合顺序里排在它之后，整页盖住了刚打开的指南。现在阅读器挪到插件管理页之后，点开即盖在最上层，返回先关指南、再退插件管理。

---

## 26H2-12.1（versionCode 60）

- **插件开发指南彻底接通**：上一版只是把它挪到插件管理页之后，仍依赖最外层 Box 的子顺序。这一版把阅读器直接叠进插件管理页内部（`Box` + `zIndex(6)`，最后绘制），和「插件开发指南」按钮同一个父容器，从结构上排除被整页覆盖的可能；返回键、关闭按钮、`PageSlide` 退出动画全部保持。同时加了 2dp 阅读进度条，读到一章的哪个位置一眼可见。
- **标签页可拖动换位**：`TabStrip` 改成等宽标签（96–172dp 按数量自适应），每个标签带 `draggable(Orientation.Horizontal)`；拖动中的标签 `zIndex` 提到最上层并加投影/1.02 倍缩放，邻居用弹簧动画让位（左移/右移恰好等于一个标签宽度），松手才真正 `state.moveTab(from, to)`，全程不会互相穿模。
- **横屏侧栏推拉动画**：`NavigationPane` 从「if 有就画」改成 `AnimatedVisibility + expandHorizontally/shrinkHorizontally`（弹簧 0.86/0.92 + 淡入淡出），内层固定宽度，展开时文字不被压扁，文件区靠 `weight` 平滑让位。
- **搜索结果恢复 Minecraft 模组图标**：`FileTypeIcon` 里 jar 走 `McModIcon` 的尺寸阈值从 32dp 降到 16dp。之前搜索结果是 18dp 小图标，正好卡在阈值下，所以「在搜索界面读 jar 图标」看起来被砍掉了；现在 Fabric / NeoForge / Forge 包的 `icon.png` 在搜索结果里同样显示。
- **搜索栏按 Windows 11 重做**：第一行是搜索图标 + 加粗关键词 + 「范围 · 所有子文件夹 · 已扫描 N 项」，右侧实时结果数；第二行是类型 / 修改日期 / 大小 / 排序四个 RefineChip（排序默认「相关度」，改动后 chip 高亮），外加「清除筛选」一次性复位。扫描量按 万 / M 缩写，不撑破一行。
- **多分片搜索更强更快**：查询按空格切词、全部命中才返回（顺序无关）；`containsIgnoreCase` 双指针比较，不再为每个文件名 `lowercase()` 分配副本；每 64 个名字检查一次协程取消，换关键词几十毫秒内停旧任务；worker 数按 CPU 核数 2–12 自适应；进度回调合并到约 90ms 一次，只推变化时快照。
- **终端增强**：「更多」菜单新增 复制全部输出（走 xterm 缓冲区，不动选中状态）、回到最新输出、^C 中断当前命令、^D 结束输入、^L 清屏；`index.html` 新增 `window.termScrollBottom` 与 `window.termCopyAll`，复制结果通过 `AndroidTerm.onCopyAll` 回传，避免在 JS 字符串和 Kotlin 之间手工反转义。
- **私有目录入口**：新增 `FeDocumentsProvider`（`DocumentsProvider`，`authorities=${applicationId}.documents`，`MANAGE_DOCUMENTS` 权限 + `DOCUMENTS_PROVIDER` intent-filter），在系统「文件」应用侧栏注册一个根，名字取应用英文全称 **File Explorer**（指向 `filesDir`）。Android 11+ 系统文件管理器本来就不展示 `Android/data`，这是唯一正规入口；文档 ID 带 `../` 逃逸防护，支持列举、读取、新建、重命名、删除与搜索。
- **新建标签页不再「假死」**：`newTab()` 原来会「已经有标签停在内部存储就直接切过去」，当前页正好是内部存储时等于把当前页重读一遍，看着像点了没反应。现在恒定新开一个落在「主页」的标签。
- **标签拖动收尾修正**：给每个标签加 `key(tab.id)`，重排时按标签而不是按位置复用组合，杜绝动画状态串到邻居；松手后先 `moveTab` 再按「槽位差值」把标签从手指位置弹回槽位，不再出现「回原位 → 又跳到目标」的两段跳。
- 版本号正式进入 **12.1**（versionCode 60），退出 Beta 编号。

---

## 26H2-12.1.1（versionCode 61）

- **安装卡在「等待系统确认」**：以前用 Ackpine 提交会话，它拉起确认界面的方式在国产 ROM 上不一定被放行——会话提交成功、确认界面始终不弹，界面就一直停在「等待系统确认」。现在改成本项目自己按官方流程走 `PackageInstaller`：写会话 → `commit(IntentSender)` → 监听结果广播，收到 `STATUS_PENDING_USER_ACTION` 才去拉起系统确认界面（`EXTRA_INTENT`），并把状态码逐个映射成中文原因（拦截 / 冲突 / 无效 / 空间不足 / 超时 …）。
- **确认界面用 Activity context 拉起**：`ExplorerState` 新增 `attachActivity / uiContext`，`MainActivity` 在 `onResume` 挂上、`onDestroy` 摘掉。Application context 发 `IntentSender` 要么被要求 NEW_TASK、要么直接被系统吞掉，这也是一直等不到确认界面的原因之一。
- **不再无限等**：等确认界面最多 60 秒、等安装结果最多 3 分钟；超时立刻收尾并把话说明白，不留一个转圈的进度条。
- **单 APK 自动回退**：会话被判超时或失败时，单 APK 改用 `ACTION_INSTALL_PACKAGE`（回退 `ACTION_VIEW`）直接交给系统安装器，并把 URI 读权限一并授予；套装（.apks / .apkm / .xapk）没有等价的系统入口，只给明确提示。

---

## 26H2-12.1.2（versionCode 62）

- **侧栏标准文件夹换成 Windows 11 那套图标**：新增 `KnownFolders`，按路径识别 桌面 / 下载 / 文档 / 图片 / 相机 / 音乐 / 视频，各自给一个带颜色的类型图标（显示器、下载箭头、文档、相片、相机、音符、影片），不再是清一色黄文件夹；`NavItem` 新增 `tint` 参数，选中态与文字颜色保持不变。
- **标准文件夹显示本地化名称**：侧栏与主页的快速访问磁贴显示「桌面 / 下载 / 文档 / 图片 / 相机 / 音乐 / 视频」，真实路径不变（仍是 `/storage/emulated/0/Desktop` 这类）。名字走 `L.t()`，简体中文 / 繁體中文 / English / 日本語 / Русский 五套齐备，新增词条放在 `I18nExtras`，不动构建期生成的字典主体。
- 快速访问顺序对齐 Windows 11：桌面 → 下载 → 文档 → 图片 → 相机 → 音乐 → 视频。

---

## 26H2-12.2.0（versionCode 63）

- **内置 Office 预览（DOCX / XLSX / PPTX）**：零第三方依赖的 OOXML 解析 + 原生 Compose 渲染。选型上放弃了 Apache POI（完整依赖 15MB 起，`MethodHandle`、`java.awt` 在 Android 上还要额外拆包）和 mammoth.js / SheetJS 的 WebView 方案（主题割裂，PPTX 也没有像样的 JS 渲染器），直接用系统自带的 `java.util.zip` + `javax.xml`，dex 体积不涨。
- **解析层**（`core/office/`）：`Ooxml.kt` 负责包结构与关系表，`Docx.kt` 处理标题继承、粗斜下划线、字号颜色高亮、对齐缩进、段前段后行高、项目符号与编号（含从样式继承的 `numPr`，python-docx 的 "List Bullet" 就是这种）、表格列宽、内嵌图片、页面尺寸；`Xlsx.kt` 走稀疏结构（不铺二维数组），支持共享/内联字符串、公式缓存值、合并单元格、列宽行高、字体填充对齐，并把百分比、千分位、日期（Excel 序列号从 1899-12-30 起算）格式化成可读文本；`Pptx.kt` 解析 `sldSz` 与幻灯片顺序，组合形状按 `chOff/chExt` 摊平，形状缺 `xfrm` 时按占位符给标题与正文兜底几何。
- **渲染层**：Word 走「白纸」版式，段落用 `AnnotatedString` 承载逐 run 样式，表格按 `tblGrid` 的 pt 宽度分配，双指缩放 70%–240%；Excel 用冻结的列字母表头 + 行号槽 + 横竖双向滚动，合并单元格跨列撑宽，点单元格在顶部显示引用、值和公式原式，多工作表切页签；PowerPoint 按 pt 坐标系绝对定位形状，横滑翻页，底部页码与左右翻页按钮，图片按目标尺寸降采样解码。
- **打开方式**：双击 `.docx / .xlsx / .pptx` 直接进内置预览，宏格式 `.docm / .xlsm / .pptm` 一并接住；右键「打开方式」新增「Office 预览（内置）」；旧版 `.doc / .xls / .ppt` 是二进制复合文档，明确提示另存为新格式或交给外部应用，不再丢进文本编辑器。

---

## 26H2-12.3.0（versionCode 64）· 代号 The Realm of the Sky

- **7-Zip 命令行引擎**：官方 7-Zip for Linux 的静态构建 `7zzs`（aarch64 与 armv7 各一份），以 `lib7zz.so` 的名字随 APK 分发。设置里可切换「内置原生引擎 / 7-Zip 终端引擎」，切换后提示重启，重启即生效；之后所有压缩、解压由 7-Zip CLI 在后台拉起执行，界面仍是原来的对话框和进度条。
- **为什么不是运行时下载**：Android 10 起，targetSdk ≥ 29 的应用被系统禁止执行自己私有目录里的可执行文件（SELinux 不给 `app_data_file` 的 `execute` 权限），所以「下载一个二进制再 exec」在现在的 targetSdk 上必然 EACCES。唯一允许 exec 的位置是 `nativeLibraryDir`，它只读、只接受安装时落盘的 native 库；把静态可执行文件改名 `lib7zz.so` 塞进 `jniLibs` 就是这条路的标准做法。为此打开 `packaging.jniLibs.useLegacyPackaging`，让 native 库按老方式解压到磁盘。
- **终端集成**：启动终端时在 `$HOME/bin` 铺 `7z` / `7zz` / `7za` 三个包装脚本（`exec nativeLibraryDir/lib7zz.so "$@"`，并给一个可写的 `TMPDIR`），终端里直接敲 `7z a out.7z .` 就能用，不需要额外配置 PATH。
- **能力差异**：7-Zip 引擎新增 RAR5、ZST 等解压支持，ZIP 可写 AES-256 加密、7Z 也能设密码（原生链路只做 ZIP）；TarZst / TarLz4 / Zst 只有解压没有压缩写入，选 7-Zip 时这几种自动回退原生引擎。tar.gz / tar.bz2 / tar.xz 是两层结构，压缩解压都跑两遍（先 tar 再单流，反之亦然）。
- **进度与取消**：CLI 走 `-bsp1`，把百分比解析后回填到原本的忙碌进度条；取消时销毁进程并如实返回「已取消」，不再把半截任务当成功。
- **代号**：正式定为 **The Realm of the Sky**，写在「关于」页，不参与包名与签名。

---

## 26H2-12.3.1（versionCode 65）

- **进度面板重做，对齐 Windows 11「正在复制」窗口**：标题按真实操作拼（「正在将 1,204 个项目从 内部存储 复制到 下载」/「正在将 xxx.zip 中的 8,959 个项目解压到 下载」/「正在将 12 个项目从 DCIM 压缩到 照片.zip」），大号「已完成 34%」，吞吐曲线 + 速度，名称 / 剩余时间 / 剩余项目三行，底部「简略信息」可展开成来源、目标、引擎、已处理量。
- **曲线图**：六等分竖线 + 四等分横线的方格纸，天空蓝面积填充 + 深蓝折线，右下角标速度；绿色全部换成深蓝 `#0B4C86` 与天空蓝 `#4CC2FF`（深色主题用深天空蓝填充）。数据每 250ms 采样一次并做指数平滑，避免锯齿。
- **展开动画**：卡片入场 `spring(0.55, 320)` 缩放淡入，图区高度 `spring(0.62, 420)`，折叠区 `expandVertically(spring)`，箭头 0→180° 弹簧翻转，收起用更硬的 spring 让回弹干脆。
- **真实数据**：复制 / 移动改成 256 KB 分块回调增量字节，速度、剩余时间、剩余字节都是真值；解压前读一遍条目表拿总项数与总原始大小，7-Zip 的百分比和原生链路的逐条回调都折算成同一套进度；压缩先扫一遍源目录算总量。没有对应数据的操作自动退化成只有百分比，不编造数字。
- **7-Zip 引擎点了没反应修复**：`binary()` 不再用 `canExecute()` 当门槛（安装器给的权限位不一定带 x，但 SELinux 允许从 nativeLibraryDir 执行），改为真的 exec 一次做自检；设置页新增状态行与「自检」按钮，把路径、退出码、错误原文直接显示在对话框里——之前失败信息写进了被对话框盖住的提示条，看上去就是「点了没反应」。

---

## 26H2-12.3.2（versionCode 66）

- **吞吐图重做语义**：横轴不再是时间窗，而是固定的 0→100% 进度（竖网格 10% 一格）。天空蓝半透明区域 = 已经走完的那一段，区域的顶边就是深蓝速度折线——速度掉下来，顶边跟着往下沉；进度停住时曲线在右端点下沉而不是堆竖墙。右侧竖线标出当前进度位置，右下角仍然是「速度：xx/秒」。深色主题用更暗的天空蓝、折线换亮蓝，保证对比度。
- **平滑折线**：相邻采样点用中点三次贝塞尔，曲线不再是折线段。
- **7-Zip 切换确实会动了**：点 chip 立刻高亮，后台跑自检（不再等结果才改状态）。失败自动退回原引擎，并把失败原因摊在设置页的红色卡片里（危险色描边 + 完整错误行），附「复制诊断信息」把原文写进剪贴板。
- **多路径回退**：自检依次试 `nativeLibraryDir/lib7zz.so` 与 `filesDir/sevenzip/7zz`（首次从 native 复制一份并自己给 x 位）——低版本 Android 允许从私有目录 exec，这条路在旧机上可用；报告里会逐条列出每个路径的失败原因（error=13 / ABI 不符 / 6 秒超时）。
- **自检不重复跑**：失败结果保留在设置页，不再每次打开设置都重启一遍子进程；要重试按「自检」。

---

## 26H2-12.3.3（versionCode 67）

- **7-Zip 引擎真正跑起来**：换掉官方 Linux 版（glibc），用 NDK 28 + 7-Zip 25.01 源码交叉编译出 bionic 版 `7zz`（arm64-v8a / armeabi-v7a），只依赖 `libc.so / libm.so / libdl.so`，libc++ 静态链入。真机上 glibc 版会被 seccomp 用 SIGSYS 杀掉（退出码 159、无输出），bionic 版不会。
- **吞吐图配色按需求纠正**：整条轨道是半透明天空蓝（未完成区域，方格透出来）；已完成部分实心深蓝，顶边仍是速度曲线；当前进度处一条深蓝竖线。
- 设置页的引擎说明同步改成「NDK 编译的 7-Zip 25.01」，不再写「官方 7zzs 静态二进制」。

---

## 26H2-12.3.4（versionCode 68）

- **吞吐图配色第三次纠正，按最终定义落地**：已完成区域 = 半透明天空蓝铺底，从 0 盖到当前进度、占满整个高度（方格透出来）；速度曲线下的面积 = 深蓝实心填充，顶边随速度升降。去掉所有描边（曲线描边、进度竖线、深蓝基线全删），只用两块颜色说话。

---

## 26H2-12.4.0（versionCode 69）

- **键盘快捷键对齐 Windows 11 文件资源管理器**：按官方键位表接入真能落地的部分——Ctrl+C/X/V/A、Delete、Ctrl+D、F2 重命名、Alt+Enter 属性、Ctrl+Shift+C 复制路径、Alt+←/Backspace 后退、Alt+→ 前进、Alt+↑ 上级、F5/Ctrl+R 刷新、Ctrl+L/Alt+D 聚焦地址栏、Ctrl+E/Ctrl+F/F3 聚焦搜索、Enter 打开、Esc 取消选择、Ctrl+Shift+N 新建文件夹、Ctrl+T 新标签页、Ctrl+N 在当前目录新开标签页、Ctrl+W 关标签页、Ctrl+Tab/Ctrl+Shift+Tab 换页、Ctrl+1…9 直跳、Ctrl+Shift+1…6 换视图、M 下载管理器、F1 帮助。
- 事件挂在文件区域那一层（`onPreviewKeyEvent` + `focusRequester`），焦点在列表上才生效：地址栏、搜索框、重命名框、终端、编辑器的输入不会被抢；有整屏视图或对话框时整套快捷键自动让位。
- 「键盘快捷键」对照表进设置页，F1 随时调出；只列真的实现了的条目，做不到的（预览窗格、Num* 树展开、Ctrl+滚轮改图标大小）不写假条目。

---

## 26H2-12.4.1（versionCode 70）

### 新增：预览窗格 / 细节窗格（Alt+P / Alt+Shift+P）

- 照 Windows 11 的两个右侧窗格：`Alt+P` 开预览、`Alt+Shift+P` 开细节，两者互斥，一次只开一个，再按一次关闭。
- 预览：图片直接出缩略图（跟随图标缩放一起变大）；纯文本 / 代码类读文件头 6KB 做文本预览，大文件不会被整个读进内存；其余类型显示大图标 + 类型名 + 名称 / 大小 / 修改时间。多选时显示「已选 N 项 + 合计大小」。
- 细节：名称 / 类型 / 大小 / 修改时间 / 路径五行；多选时列出前 12 项。
- 布局：默认关闭，触屏布局完全不受影响。宽屏（≥560dp）窗格靠右占 268dp，列表区域真的让出位置；窄屏作为 208dp 浮层压在右侧，带 8dp 投影，右上角「关闭」随时收起。

### 新增：Ctrl+鼠标滚轮调图标大小

- 1.0 为默认，范围 0.75～1.8，一格 0.08。只对带 Ctrl 的滚轮生效，普通滚轮仍然滚列表；不带 Ctrl 的事件完全不消费，触摸板 / 触屏滑动行为不变。
- 生效范围：详细信息行的图标与行高、大图标视图的格子宽度与图标、列表视图的图标与行高。

### 新增：其余键位

- `Shift+F10` 打开选中项右键菜单（多选走批量菜单，没选中就弹文件夹背景菜单），锚点取命令栏「更多」按钮位置，走 `FluentMenuOverlay` 的屏幕边距钳制。
- `F10` 打开命令栏「更多」菜单。
- `F6` 在地址栏 → 搜索框 → 文件区之间循环焦点（新增 `focusBodyTick`，界面观察后重新 `requestFocus`）。
- `Ctrl+Shift+E` 打开导航窗格（本应用导航窗格是平铺列表、没有树形展开，对应动作是整体打开而非「展开全部」）。
- `Ctrl+加号`（含 `Ctrl+=`）列宽自适应：日期列 112→88dp、大小列 96→64dp、类型列收起，名称列吃掉剩余宽度；再按一次恢复默认列宽。

### 新增：鼠标 Ctrl+单击累加选择

- 物理 Ctrl 按下时单击行 / 图标 = 切换该项选中状态，与 Win11 一致；不按 Ctrl 的单击仍是单选。Ctrl 状态由 `onPreviewKeyEvent` 实时写入 `ctrlHeld`，触屏永远为 false。

### 未实现（如实说明）

- `Num*` / `Num+` / `Num-`：Windows 里这三个键是展开 / 收起导航窗格的树节点，本应用的导航窗格是扁平列表，没有可展开的节点，实现出来只会是空动作。
- `Ctrl+鼠标拖拽` 复制：应用内没有「把文件拖到另一个文件夹图标上」的拖放语义，长按拖拽在鼠标下是框选，改掉会破坏现有交互。
