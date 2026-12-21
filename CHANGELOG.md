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

标签标题也跟着改：内部存储根目录的目录名是 `0`，`titleFor()` 直接用 `File(path).name` 会把标签写成「0」，现在按路径识别，固定显示「内部存储」。已经有标签停在内部存储时，再点「+」直接切到那个标签，不再复制一份；「在新标签页中打开」某个子目录仍照常新开。

### 改进：压缩包图标改用现成素材

- 10.19 那套图标全是手绘，方向错了。现在 zip / 7z / rar / tar / gz / tgz / bz2 / xz / iso / cab / jar / war / xpi / deb / rpm 用 `file-icon-vectors 1.0.0`（MIT）的现成图标，转成 VectorDrawable 放进 `res/drawable`，图形未改动。
- 同容器别名复用真实图标：cbz → zip、cbr → rar、cb7 → 7z、cpio / xar → tar、lzma → xz。
- 只有 zst / lz4 / lz / lzh / lha / wim 在开源图标库里确实没有素材，才按折角纸 + 主色 + 标识块自绘，视觉语言与素材一致。对应的许可登记见 `THIRD-PARTY-NOTICES.md`。

### 验证

`:app:assembleRelease` 通过；`aapt2` 核验 versionCode 35 / 26H2Beta10.20；`apksigner verify` 通过，证书 SHA-256 未变。加密写包、无密码拒绝提取、正确密码还原原文已在 JVM 上用同一个 zip4j 版本跑通。真机仍需确认弹框时机、中文路径加密包的读取与图标观感。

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

## 26H2-12.5.0（versionCode 71）

包名目录不再靠念名字认。

### 新增

- **/Android/data 与 /Android/obb 的应用图标角标**：这两个目录下的子目录名就是包名，现在在文件夹图标右下角叠一张该应用的真实启动图标，一眼就能分出是哪个应用的目录。角标按宿主图标大小分三档（≥40dp→18dp、≥26dp→14dp、其余 11dp），带 0.5dp 细边和圆角裁切，和 Win11 的徽标尺寸感一致。
- **桌面文件夹图标**：侧栏与快速访问里的「桌面」不再是通用显示器图标，改为自绘的多色图标——蓝色文件夹正面压一台显示器，屏幕里有白色窗口块、天空蓝任务栏与支架底座，共 9 个纯色路径，没有任何渐变。这一项传 `Color.Unspecified`，因此不会被侧栏统一着色覆盖。

### 改进

- **新增统一动效规格**（`ui/Motion.kt`）：三档时长（110 / 180 / 260ms）配 Fluent 的 Standard、Decelerate、Accelerate 三组贝塞尔，位移用 0.86 阻尼、强调动作用 0.72 阻尼。此前各处时长各自为政，同一个界面里菜单 180ms、抽屉 260ms、颜色切换干脆没有过渡，视觉上是一跳一跳的。
- **视图切换淡入淡出**：详细信息 / 大图标 / 列表三种视图之间切换改为 180ms 交叉淡入，不再硬切。
- **行与侧栏项底色过渡**：文件行、图标磁贴、侧栏项目的选中与悬停底色从瞬时切换改为 110ms 颜色过渡，鼠标扫过时不再闪。
- **应用图标角标加载**：72px 位图、128 条 LRU 缓存、4 路并发信号量，加载失败的包名记入 miss 集合不再重试，滚动整个 data 目录不会反复打 PackageManager。

### 说明

- 角标只对真正的包名形状目录生效（`^[A-Za-z][A-Za-z0-9_]*(\.[A-Za-z0-9_]+)+$`），形如 `com.tencent.mm` 才贴图标，`files`、`cache` 这类普通子目录不受影响。
- 桌面图标为纯矢量路径绘制，跟随系统深浅色不改变配色，与回收站、文件夹双态图标的处理一致。

## 26H2-12.6.0（versionCode 72）

设置页重做、鼠标拖放、符号链接。

### 新增

- **设置页重做为整页**：不再是挤在一个居中对话框里的长条滚动，改成左侧七类导航（外观与布局 / 文件与列表 / 传输与下载 / 压缩与解压 / 权限与终端 / 扩展与集成 / 关于）加右侧分组卡片，每组都有标题与一行说明；窄屏左列自动收成顶部横向分类带。顶部搜索框可按标题、说明、关键词跳到对应分类。Esc 或返回键关闭。
- **鼠标拖放**：连接鼠标时，长按文件或文件夹 300ms 即可拖动，拖到文件夹行上松手执行移动；按住 Ctrl 松手是复制。拖动时显示跟随指针的浮标（图标 + 名称或「N 个项目」+ 当前判定「移动 / 复制」），落点行以强调色高亮；拖已选中的项会把整组一起带走。触屏手势、点选、双击、右键菜单、框选全部保持原样。
- **创建符号链接（右键菜单）**：文件与文件夹的右键菜单新增「创建软链接…」，可改链接名、可指定落在哪个目录，多选时批量创建（名字为「基名_原文件名」）。对话框里会就地提示当前目录是否属于 FUSE 内部存储、能否建成。
- **终端命令 mklink**：终端 `$HOME/bin` 里自动铺设 `mklink`，语法对齐 Windows 的 mklink 但按 Android 情况改了两处——`-d` 可省略（自动判断），新增 `-f` 覆盖同名项；支持相对路径、`-h` 帮助；失败时区分「FUSE 禁止 symlink」「文件系统不支持」「已存在」等原因并给出替代做法。

### 改进

- **创建失败可回退**：符号链接先走进程内 syscall，被拒后再用 root 或 Shizuku 的 `ln -s` 重试一次，成功时在提示里标明走的是哪条通道。
- **图标大小与紧凑列宽持久化**：这两项以前重启即还原，现在写进设置，并且在设置页里可以直接调（四档预设）。
- **设置页可直接开窗格**：预览窗格（Alt+P）与细节窗格（Alt+Shift+P）在设置里有开关，触屏用户不必外接键盘。
- **快捷键帮助补充拖放**：F1 帮助里新增鼠标长按拖动与多选拖动两行。

### 说明

- 符号链接受系统限制：`/storage/emulated`（内部存储）由 FUSE 挂载，内核直接拒绝 symlink，因此在那里创建必然失败——应用会明确说明原因，不会假装成功；`/data` 等真实文件系统在开启 Root 或 Shizuku 后可正常创建。
- 拖放为键鼠专属能力，触屏长按仍是原来的菜单/框选逻辑，互不干扰。

---

## 26H2-12.7.0（versionCode 73）

删除卡死、设置页重做第二版、闪退兜底、标签栏果冻。

### 修复

- **「正在移到回收站」面板永久停在「正在准备…」**：删除流程只起了一个空进度对象，既没写项目总数也没写字节总数，进度比例恒为空值，面板于是永远走「准备中」分支；收尾语句又放在 IO 块之后，只要有一项在写回收站元数据时抛错，收尾就被跳过。现在一进删除就写入总项数、总字节与「正在移入回收站」阶段，逐项推进已处理项数与字节数（文件已不存在也照样推进），单项失败只记原因不中断整批，`try/finally` 保证面板一定关闭；结束时状态栏给出「已移入 N 项 / 直接删除 N 项 / 失败 N 项（首条原因）」。
- **部分按钮一点就闪退**：主状态协程原先没有异常处理器，后台操作（删除、压缩、解压、传输、终端、插件宿主）里抛出的任何异常都会冒到主线程把进程带走。现在统一挂 `CoroutineExceptionHandler`，异常被收起成状态栏提示「操作中断：…」，应用继续可用。
- **设置页按钮额外防护**：设置页内所有会触达子系统的按钮（终端、Shizuku 授权、插件管理、7-Zip 自检、引擎切换、各类开窗）都套了捕获层，失败只提示原因，不再带崩应用。

### 改进

- **设置页视觉重做**：顶栏改成 56dp 的一条——返回、标题、胶囊搜索框（自绘输入框，带清除），不再让搜索框和标题抢位置。左侧 252dp 导航每项由 28dp 圆角图标块、标题与一句说明组成，选中项加左侧强调色竖条；窄屏的横向分类带改为实心强调色胶囊。右侧每个分类开头加页头（38dp 图标块 + 标题 + 说明），分组卡片圆角统一 8dp、行高不低于 54dp、分隔线按有无图标缩进 44/14dp，单选胶囊改为 13dp 全圆角、选中实心强调色 + 半粗。搜索结果每条自带所属分类胶囊，点击直接跳到该分类。
- **标签栏果冻形变**：拖动标签靠近相邻标签并继续朝它移动时，被挤的那一个沿拖动方向位移、横向压扁（最多 26%）、纵向轻微拉伸，形心贴在被挤压的一侧，用低阻尼弹簧（0.42）回到原位，松手或拖动到别处立刻回弹。挤压深度按拖动标签边缘侵入相邻槽位的距离计算，上限为槽宽的 55%，越过换位阈值即停止挤压，避免和标签重排打架。


### 说明

- 挤压是纯视觉层（`graphicsLayer`）形变，不参与命中测试与标签重排逻辑，因此不会影响点击与拖放判定；标签数少于 3 个或未越过换位阈值时不会出现形变。

---

## 26H2-12.8.0（versionCode 74）

亚克力材质：半透明底色 + 真实背景模糊。

### 新增

- **亚克力玻璃材质**（`fluent-ui/…/FluentAcrylic.kt`）：分三步——需要被盖住的主内容层挂 `acrylicSource`，由 Haze 单独录一层离屏纹理；玻璃面板挂 `acrylicGlass`，按屏幕坐标从纹理里取自己**背后**的像素做高斯模糊，再叠一层 0.6 左右不透明的底色和极淡噪点。取的是背后真实内容（滚动的文件、图标、壁纸），不是把面板自己模糊，所以面板里的文字始终是清的。
- **覆盖到所有浮层**：设置、应用管理、插件管理、ADB、局域网、网络、MCP、回收站这些整页（`AcrylicPage`），以及右键菜单面板、进度面板都换成玻璃；底色不透明度 0.60～0.72，能透出模糊背景又压得住文字底噪。
- **亚克力强度开关**：设置 → 外观与布局新增「亚克力模糊」，关闭 / 标准 / 强三档。关闭时不跑模糊 pass、只留半透明底色（模糊在老 SoC 上是要花帧的）；标准 26dp，强 39dp 且底色更薄。默认标准，写入设置持久化。

### 改进

- **窗口 chrome 透明度拉高**：标签栏、命令栏、导航窗格、状态栏的底色由 0xF2/0xE6 降到 0xE6/0xD6（深色 0xE6/0xDC），`micaChrome` 的竖向渐变端点从 0.92/0.75 降到 0.84/0.62（浅色 0.92/0.78），Mica 壁纸的色晕能透出来，不再是两块实心灰板。
- **不支持时的降级**：Android 11 及以下没有 RenderEffect，模糊不可用，此时底色自动加厚 0.32 不透明度，观感仍是「半透明卡片」，不会出现文字糊在花背景上的情况。

### 说明

- 对话框（`FluentDialog`）走的是独立的 Dialog 窗口，跨窗口取不到背景纹理，因此仍是接近实心的卡片；要让它也半透明就得把对话框从独立窗口改成同窗口浮层，那会牵动返回键、输入法、点击遮罩一整套行为，本轮没有动。

---

## 26H2-12.8.1（versionCode 75）

亚克力观感与边缘灰带修复。

### 修复

- **玻璃贴边一条约半厘米的灰带**：两个原因叠在一起。其一，采样源（`acrylicSource`）挂在带 `safeDrawingPadding()` 的主 Column 上，录出来的纹理上下各缺一条状态栏/导航栏高度的边，而玻璃面板是全屏坐标，贴边那段采样落到纹理的空白区；其二，空白区落到 Haze 的 `fallbackTint` 上，画的是纯色底，和「模糊内容 + 底色」的合成结果差一档明度，于是读成一条灰带。修法是让采样源自己盖满整屏（内容的内边距改到源层里面做），并把 `fallbackTint` 设成全透明——取不到样就留空，交给等厚的薄纱兜底，不再画第二层色。没有用不透明边框去盖。
- **强档反而更闷**：以前「强」档只加半径不减底色，两层一起变厚，模糊等于白做。现在强档半径 ×1.4 的同时把薄纱减 0.05，靠半径换通透。

### 改进

- **底色改成真·亚克力的厚度**：薄纱总不透明度从 0.60～0.72 提到 0.80～0.86（整页 0.82、菜单 0.86、进度面板 0.88）。亚克力本来就是「毛的纸」而不是「玻璃」，底色薄了背后的图标和文字就会抢视线。
- **模糊半径加倍**：标准档 26dp → 44dp，「强」档 62dp。之前那个半径只是把图标虚化，不够形成连续的一片。
- **补齐亚克力该有的四层**：底色（underlay，比薄纱薄 0.20）→ 模糊内容（叠 0.20 同色 tint 柔化）→ 薄纱（顶亮底暗的竖向渐变，处处等厚）→ 顶部 1px 白色亮线（两端淡出）+ 1px 外描边（0.55 透明度）。噪点从 0.012 提到 0.020。
- **不能模糊时不再白跑一遍**：Android 11 及以下或用户关掉模糊时，不再挂 hazeEffect（挂上只是把未模糊的内容重画一遍），直接把薄纱加厚 0.14 顶上。

---

## 26H2-12.9.0（versionCode 76）

两侧窗格可拖宽 + 预览栏按 Win11 重做。

### 新增

- **横屏两侧窗格可拖宽**：侧边栏（左）与预览栏（右）各加一条 10dp 命中区的分隔条，鼠标悬停变强调色细线并换成左右拉伸光标，按住直接拖；触屏同样是直接拖，不用长按。双击分隔条复位（侧边栏回自动宽度、预览栏回 268dp）。范围：侧边栏 56～屏宽−300dp，预览栏 56～屏宽−300dp，低于下限就不再压，避免把文件区挤没。
- **宽度写入设置**：两个宽度都持久化，落盘做了 500ms 防抖，拖的时候不会每帧写一次 SharedPreferences。
- **「紧凑度」连续量**：新增 `PaneMetrics(width, compact)`，compact 是 0～1 的连续值（168dp→56dp 线性映射），两侧窗格里所有会变的东西都读它，而不是在阈值上二选一。所以缩窄时文字是渐隐的、图标是渐移到横向正中的、预览卡片是渐矮的——最后只剩一个图标，不会出现「哗一下换一套布局」的跳变，也没有内容被裁切（穿模）。

### 改进

- **导航窗格图标模式**：只剩图标时，导航项的图标推到横向正中、文字与右侧 × 一起淡出；分组标题在文字读不出来之后换成一条细线保留分组感；卷条目的容量条与名称一起退场；底部「设置」入口只留齿轮。
- **预览栏按 Windows 11 预览窗格重做**：
  - 顶部加一行小标题（预览 / 详细信息）与右侧关闭按钮；
  - 预览区改成一块浅色圆角卡片（`controlFill` + 1px 边），图片按比例居中放进卡片，文本/代码显示文件头摘录，其余类型出大图标；
  - 文件名用半粗正文、最多三行，下面一行灰色类型说明；
  - 一条分隔线之后是属性行：**标签在上（小、灰）、值在下（正文色）**，依次是大小、修改时间，细节模式再加位置与类型——这就是 Win11 预览窗格的排法；
  - 多选时预览区显示项目数与合计大小，下面是前 14 个文件名；细节模式列全部选中项；
  - 窄到只剩图标时，预览卡片收成与图标同宽的小方块，文字整段淡出。
- **窄屏浮层**：竖屏下预览栏仍压在列表右侧，补回了投影；宽屏是真正的第三列，不加投影也没有分隔双线。

---

## 26H2-12.9.1（versionCode 77）

修窗格拖宽时整块左右抖。

### 修复

- **拖分隔条时窗格疯狂抖动**：这是坐标系用错了。分隔条贴着被拖窗格的边，窗格一变窄，分隔条自己就跟着左移；上一版用分隔条**自己的局部坐标**算拖拽量，于是变成「窗格缩 → 分隔条左移 → 指针相对它反而右移 → 判成要变宽 → 窗格又变宽 → 分隔条右移 → 指针相对左移 → 又判成要变窄」的正反馈，画面以帧率为节拍来回抖，看起来就像「它老想弹回原来的宽度」。
- 现在按下时记一次「指针窗口坐标 + 当时宽度」，之后每帧只用「指针当前窗口坐标 − 按下时窗口坐标」推目标宽度，分隔条自己怎么移动都不参与计算。抖动从根上没有了，拖多少就是多少。
- 顺带把两个窗格的上限改成互相扣减：侧边栏上限 = 屏宽 − 预览栏实际占位 − 260dp，预览栏上限 = 屏宽 − 侧边栏实际占位 − 260dp。以前两个上限都只按屏宽算，同时展开时会互相抢空间，一方被压回去看起来也像「弹回原状」。

---

## 26H2-12.9.2（versionCode 78）

横屏地址栏与搜索框按 2:1 分宽度。

### 改进

- **地址栏 / 搜索框宽度比**：横屏下地址栏占 2/3、搜索框占 1/3；竖屏保持各占一半——竖屏上搜索框再窄就没法输入完整关键词了。之前两边都是 `weight(1f)`，实际是 1:1，不是 2:1。

### 说明

- 两个 `weight` 必须成对给：Compose 的 `weight` 是按同一行内所有带权重的子项之和分配剩余宽度，只改地址栏那一个的话，比例会变成 2:1 的反向（地址栏拿 2/3 是靠「2 对 1」这个比例算出来的，单改一个数字会算偏）。

---

## 26H2-12.9.3（versionCode 79）

预览窗格改成「选中才出现」，并修好缩略图卡旧图、窗格开关不落盘两个问题。

### 改进

- **预览窗格不再常驻**：以前只要 Alt+P 打开预览，右边就永远挂着一条栏，哪怕一个文件都没选——既占地方，也不像 Windows 11 文件资源管理器。现在它是「选中项为空就收起来、一选中就滑出」，取消选中（点空白处、返回上级、切换标签）自动收回。
- **进出动画**：窗格用横向滑入滑出，列表的让位空间与窗格位置同时由一条弹簧驱动（`Motion.move()`），所以是「列表被一起推开」而不是先挤一下再滑；退场走「快速淡出 + 加速滑出」，比进场略快，符合 Win11 那种「收回要干脆」的手感。竖屏浮层同样滑出并保留投影。
- 细节窗格（Alt+D）与预览窗格共用这套显隐规则。

### 修复

- **快速连点选中时预览图卡在上一个文件**：`rememberThumbnail` 原来用 `produceState(initialValue = 缓存, key = path)`。`produceState` 换 key 只是重启生产协程，它内部那个 `MutableState` 还是旧的——新图的解码还没跑完（连点时会不停被下一次选中打断），界面上就一直留着上一次的位图，看起来就是「卡住不刷新」。改成 `remember(path) { mutableStateOf(...) }` + `LaunchedEffect(path)`：换文件立刻得到一份全新的状态，旧图马上消失、显示类型图标占位，新图解码完成再贴上来；同时旧协程被自动取消，不会出现两次解码抢同一个 `thumbCache` 的情况。文件列表网格里的缩略图也一起受益（滚动复用时同样不再粘旧图）。
- **设置里开的预览选项重启后被取消**：`previewPane` / `detailsPane` 的初值是写死的 `false`，`persistSettings()` 里也没有这两个键，设置页那两个开关只改了内存里的值、没落盘。现在两者都从偏好读取初值、由 `persistSettings()` 统一写入，设置页开关与 Alt+P / Alt+D 快捷键都会立刻落盘。
- **顺带统一落盘口**：`iconScale`、`fitColumns`、亚克力强度、侧栏宽度、预览栏宽度原先散在 `restartForRoot()` 里写，`persistSettings()` 只写了一半的设置。现在全部收进 `persistSettings()`，`restartForRoot()` 改成先调它再补 root 两个键——以后新增开关只要加一行，不会再出现「某个选项重启就丢」。

---

## 26H2-12.9.4（versionCode 80）

预览窗格改成一份完整的文件报告，预览卡片也重做。

### 新增

- **预览卡片四路取图**：图片解码到 1280px 长边（ARGB_8888，保留透明通道）、视频抓 1 秒处关键帧、音频取内嵌专辑封面、APK 直接抽安装包图标——以前这四类里只有图片有画面，其余全是类型图标。
- **角标**：图片挂「原图宽 × 高」，视频挂「分辨率 · 时长」，音频挂时长，APK 挂版本名。角标取的是文件自身元数据，不是降采样后位图的尺寸。
- **解码占位**：解码期间显示一块缓慢呼吸的浅色块，`40ms` 级的硬切没有了；点预览卡片直接打开该文件。
- **属性表按类型换表**，共六组：
  - **常规**：名称、类型、扩展名、大小、精确字节数；
  - **路径**：所在文件夹、完整路径、层级深度，符号链接额外给「链接指向」；
  - **时间**：修改时间、创建时间、访问时间、距今多久（创建/访问走 NIO `BasicFileAttributes`，`java.io` 只有修改时间）；
  - **权限**：可读/可写/可执行/隐藏/是否符号链接，再加 `rwxr-xr-x（755）`、所有者、所属组（`PosixFileAttributes`）；
  - **内容**：文件夹给直接子项与文件夹/文件分布；图片给分辨率、宽高比、总像素，再接最多 16 项 EXIF（相机厂商、型号、镜头、光圈、快门、ISO、焦距、闪光灯、白平衡、拍摄时间、软件、方向、GPS）；视频音频给时长、画面尺寸、旋转、码率、MIME、标题、艺术家、专辑、日期；APK 给包名、版本名、版本号、应用名、minSdk、targetSdk、权限数；文本代码给行数、字符数、缩进用制表符还是空格、CRLF/LF、BOM 编码判定；压缩包给条目数（超过 256MB 不扫，避免点一下就长时间占 IO）；
  - **校验**：SHA-256，8MB 以内算全文，更大的算前 1MB 并在标签上注明范围。
- **多选汇总**：项目数（文件夹/文件各多少）、合计大小、按类型分布（取前 6 类）、前 14 个文件名与剩余数量。

### 改进

- 预览图与属性都有独立 LRU（位图 48MB，按字节计），切回来的文件不再重新解码。
- 换选中项时预览栏滚动位置归零，不会沿用上一项的滚动位置。
- 属性里的路径、哈希、权限、层级等用等宽字体，数字对齐后更好扫读。

---

## 26H2-12.10.0（versionCode 81）

一次整体对齐 Win11 的更新：分组、面包屑折叠、查看菜单补全、关于页改成整页，外加新应用图标与三个 bug 修复。

### 新增

- **分组依据**：排序菜单里新增「分组依据」二级项——无 / 名称 / 类型 / 修改日期。分组后详细信息与列表视图按组插入 26dp 的组头（半粗标题 + 该组项目数），组内顺序沿用当前排序。
  - 名称分组按 Win11 的排法：A→Z 在前，数字与符号归到「#」，中文单列一档排在最后；
  - 日期分组按「今天 / 昨天 / 本周 / 本月 / 今年 / 更早」，由近到远，本周以周一为界。
- **面包屑折叠**：路径超过四段时，中间几段折成一个「…」，只留最前一段和最后两段；点「…」弹出被折掉的层级，逐段可跳。以前地址栏是一直往右滚，前面的层级根本摸不到。
- **查看菜单补全**：新增「缩略图大小」（小 / 中 / 大，等同 Ctrl+滚轮的三档）、「显示文件扩展名」、「显示隐藏项目」。缩略图大小三档直接写 `iconScale`，与滚轮缩放共用同一个值，不会出现两套尺寸互相打架。
- **关于页改成整页**：不再是一个对话框，排法照 Win11「系统 → 关于」——顶部大卡片放图标、名称、版本、versionCode 与一句介绍；下面分「设备规格 / 构建信息 / 许可与致谢 / 诊断」四段卡片。设备段给型号、Android 版本、系统构建、CPU 架构、屏幕 dp 与密度、界面方向、运行内存上限；构建段给包名、版本名/号、构建类型、Compose 版本、压缩引擎与 libarchive / 7-Zip 版本、签名证书 SHA-256 前 16 位；许可段给 MIT、作者、第三方组件清单（12 项，逐条注许可）；诊断段可一键把版本、设备、ABI、引擎、签名复制到剪贴板，报问题时贴这段就够。

### 改进

- **新应用图标**：深蓝渐变底 + 天蓝文件夹 + 四格窗格（呼应文件管理器的多窗格视图）。全部用矢量路径重画，圆角一律用三次贝塞尔而不是 arc 命令，避免个别渲染器把圆角画歪；同时补了 `<monochrome>`，Android 13 的主题图标能跟着系统配色走。

### 修复

- **改完图片回来缩略图不刷新**：缩略图缓存之前只按路径做键，同一个文件被编辑器改过之后，`remember(path)` 还是旧值，列表里一直是改之前的图。现在键里带上大小与修改时间（`path|size|lastModified|目标像素`），文件一变就是新的缓存条目，重新解码。
- **离开搜索结果后搜索框残留旧关键词**：`navigateTo()` 会把 `searchQuery` 清空，但地址栏里的输入框是局部状态，不同步，于是正文已经是普通目录、搜索框里还挂着上一次的词。现在跟随 `searchQuery` 同步。
- **弹出存储后预览可能贴出旧画面**：`SafeEject` 只清了列表缩略图缓存，预览卡片那份独立缓存没清；重新挂载同一路径时会命中弹出前的位图。现在两处一起清。

---

## 26H2-12.11.0（versionCode 82）

内置的四个查看器全部重做：图片、视频、音频、文本。骨架照 Win11 的应用窗口逻辑（顶部命令栏、底部状态栏、宽屏右侧信息栏），但排法与控件都重新做过，不套用它的界面；功能面扩到原来的一到四倍不等。

### 新增

- **四个查看器共用的外壳**：新增 `ui/ViewerShell.kt`，一套 `ViewerTopBar`（返回 + 两行标题 + 最多四个图标动作）、`ViewerCommandStrip`（可横滚的文字命令条，窄屏也不挤成两行）、`ViewerStatusBar`（底部数值栏）、`ViewerInfoPanel`（信息栏，宽屏在右侧、窄屏改成底部抽出浮层）。四个查看器不再各写一套标题栏，动效、内边距、命中区全部统一。
- **图片查看器**：
  - 同目录图片自动归成一份清单，左右滑、按钮、底部胶片条三种方式都能切上一张/下一张，标题栏显示「3 / 27」，最后一张再往后翻会提示而不是静默无反应；
  - 双指缩放、双击在原尺寸与 250% 之间切、放大后拖动自由移，「适应」「1:1」两个命令直接归位；
  - 向左/向右旋转以 90° 累加（不是只能转一次）、水平镜像、适应窗口；
  - 幻灯片：开启后 3.6 秒自动翻一张，到头停下，画面上有播放中提示；
  - 底部胶片条读出同目录缩略图（走过去重缓存，不再每次重解码整张），当前项描边强调，并自动把当前项滚到可见位置；
  - 详解信息面板：格式、真实像素、体积、旋转角度、镜像状态，再加上属性表（EXIF、时间、路径、校验都在里面）；
  - 设为壁纸、分享、用其他应用打开；点九图（`.9.png`）点开就默认叠参考线，并给出切图信息。
- **视频播放器**：
  - 同目录视频做成播放列表，面板可从底部抽出，点一条直接切集，标题栏给「2 / 8」；
  - 双击画面左半/右半各跳 10 秒，单击切控制条显隐；控制条压在半透明黑底上，不挡画面；
  - 进度条可拖，拖动时时间跟着手指走而不是跳回起点；
  - 倍速条 0.5 / 0.75 / 1 / 1.25 / 1.5 / 2，弹簧展开与收回，选完自动收起；
  - 循环（单集）、画面比例三态（适应 / 铺满 / 裁切）、静音；
  - 一键截图：按当前播放位置从原文件取帧，存成 PNG 落在源文件同目录，文件名带时间戳，存完立即刷新列表；
  - 播放失败不再只是黑屏，给错误原因和「用其他应用打开」。
- **音频播放器**：
  - 读出内嵌专辑封面做正张大图（取不到才回落到音乐图标），旁边给艺术家与专辑；
  - 同目录音频播放列表，上一首/下一首、点击切曲；
  - 循环三态（关 / 单曲 / 列表）、随机、倍速循环切换；
  - 睡眠定时（15 / 30 / 60 分钟，到点暂停并提示），命令条上直接显示剩余档位；
  - 前进/后退 10 秒，进度条可拖。
- **文本查看器**：
  - 行号栏（开启时自动关掉自动换行，保证逻辑行与视觉行一一对应；行号随纵向滚动同步位移）；
  - 自动换行与行号互斥联动，关掉换行时正文进入横向滚动，长行不再被折断；
  - 字号五档（13 / 15 / 17 / 19），行高按 1.52 倍跟字号一起缩放；
  - 只读预览开关，看代码时不会误触改到文件；
  - 跳转行：输入行号直接定位并把光标放到该行首，视图滚到对应位置；
  - 统计条：字符、行、词、空行、最长行、文件体积，一键展开/收起；
  - 状态栏改成三段：第 N 行第 M 列（含选中字符数）／语言 · 行数 · 字符数／编码（含「有损」「只读」标记）；
  - 复制全文到剪贴板；
  - 原有的查找替换、编码切换、代码结构（内置扫描器 + TreeSitter 实验通道）、语法高亮、另存为全部保留。

### 改进

- 图片与文本查看器在宽屏（≥ 720dp）把信息栏固定在右侧一列，窄屏改成底部 55% 高的浮层，点空白处收回；两者共用同一份属性数据源，不再各算一遍。
- 视频控制条与命令条统一压在半透明黑底上，白色前景，暗色视频下也不会出现「按钮比画面还亮」。
- 音频播放器的进度、播放键、切曲键做了尺寸分层（60dp 主键、40dp 次级、36dp 微调），命中区不再一样大。

### 修复

- **图片查看器切文件后缩放状态残留**：缩放、偏移、旋转原本是整页共用的状态，切到下一张还带着上一张的 250% 和位移；现在按文件路径分键，切一张就是干净的一张。
- **音频封面读取阻塞主线程**：封面与标签改在 IO 线程用 `MediaMetadataRetriever` 读，读完再上屏，不再在组合期同步解大图。
- **文本编辑器在换行开启时行号会错位**：折行后逻辑行和视觉行对不上，行号会越滚越偏；现在两者互斥，开行号必关换行。

---

## 26H2-12.11.1（versionCode 83）

修 12.11.0 暴露出来的两类问题：关于页按钮直接闪退，以及查看器在手机上文字过多、局部互相遮挡。

### 修复

- **关于页任意按钮必崩**：诊断段的「复制诊断信息」「键盘快捷键」、许可段的「查看」三处原本都会去写全局 `infoBar` 或全局 `dialog`，叠在整页关于页之上时直接抛出异常退出。现在三处全部改成页内状态——复制结果在按钮下方就地显示一行反馈，快捷键与第三方组件改为卡片内展开/收起（高度用弹簧动画过渡），不再走全局浮层。复制路径另加 `runCatching` 兜底，取不到剪贴板只提示不崩。
- **第三方组件清单改为逐条列出**：组件名、许可、用途三列，不再是一段长文本塞进对话框，手机上也不用横向找行末。

### 改进

- **查看器命令栏改成折叠式**：默认只铺前 5 条命令，其余收进「更多 +N」，点开再全部展开、可横滚，点「收起」回去。手机上再也不会出现一排小字挤成一团、点不中的情况。
- **顶栏窄屏只留标题**：屏幕宽度小于 420dp 时副标题自动隐藏，标题栏高度从 52dp 收到 48dp，命令条不会被顶成两层。
- **底部状态栏整条可横滚**：图片查看器的「缩放 / 体积 / 旋转」和文本查看器的三段状态都改成可横滚，提示文案只在 600dp 以上显示，窄屏不再互相覆盖。
- **避让系统导航条**：图片查看器状态栏、视频底部控制条都加了导航栏内边距，手势条不会压住进度条和按钮。
- **音频播放器中部可滚动**：小屏或开着信息栏时，封面与主控区不再被压扁或截断，可以正常滚动看完。
- **图标按钮补上真实动效**：顶栏图标按下缩到 0.84 再带过冲弹回（阻尼 0.32），旋转按钮额外把图标朝对应方向甩 90° 再落回；命令条的每条文字命令按下也有 0.94 的回弹。全部走弹簧而不是线性补间，手感是「按到实体按钮」。

---

## 26H2-12.11.2（versionCode 84）

查看器第二轮：命令条彻底换成图标，图片缩放与平移重做手感，修掉放大后图片盖住顶栏的图层问题。

### 改进

- **命令条改成图标工具条**：四个查看器不再铺一排文字。默认平铺 6 个图标按钮，其余收进「更多」，展开是一块三列的图标面板，每格「图标 + 一行标签」，认得出又好看；打开/收起是弹簧高度，每格按下 0.92 回弹。图标按动作语义统一映射（旋转/翻转走刷新箭头，上一项下一项走左右箭头，截图走相机，信息走信息，参考线走网格……），四个查看器里同一个动作长得一样。
- **图片缩放范围收敛**：最大放大从 12 倍收到 6 倍，双击与「1:1」统一到 2 倍。以前双击直接冲到 2.5 倍，再往上轻易就是 12 倍，画面巨大，自然觉得「划好几下都到不了边」。

### 修复

- **放大后平移慢、划丢**：平移量之前没有任何边界，手指划多少图就飘多少，飘出可视区后要往回找，看起来就是「划半天不动」。现在按图片真实显示尺寸（位图尺寸 × 适应缩放 × 当前倍数）算出可移动范围，每帧把偏移夹在边界内：放大后一次划到底就是边，不会越划越远，也不会把图划丢。
- **图片盖住顶栏**：`graphicsLayer` 默认不裁剪，放大后的位图会溢出容器，而它在布局里排在顶栏之后，于是画在了顶栏上面，出现「图片穿过工具栏」。现在图片容器和图形层都开了裁剪（`clipToBounds` + `layer.clip`），放大、旋转、镜像都只在自己那块区域里，顶栏与状态栏永远在上层。

---

## 26H2-12.12.0（versionCode 85）

APK 改包整条链路重做，并把「提取出来的包装不上」这个老问题从根上修掉。

### 新增

- **两套内置签名证书**：`默认签名`（CN=File Explorer Default）与 `自带签名`（CN=File Explorer Self），随包发行、有效期 30 年，别名与口令全部内置。旧的测试证书保留为「旧版测试证书」，历史改包结果不会突然失效。用户只需要选证书、勾方案，不用再填 alias / 口令。
- **签名面板重做**：目标卡先回读当前包的 V1/V2/V3 状态，下面单选证书、三段方案开关（V1 JAR / V2 全文件 / V3 密钥轮换）带推荐提示，点「开始签名」即跑完整链：去旧签名 → 4 字节对齐 → apksig 签名 → 回读校验。完成后直接给结果卡：体积、签名人数量、V1/V2/V3 勾选状态，并带「安装 / 打开目录 / 分享」。
- **改包流水线重做**：解包 → 编辑 → 回包 → 对齐 → 签名 → 校验做成时间线，每步给状态点与动作；新增「一键跑完」：本地 zip 解包、回包、zipalign、重签、校验一条命令跑到底，全程不走 Termux。要改 `res/` 与二进制 Manifest 时仍走 apktool 通道（`apktool d` / `apktool b` 按钮就地给出），两条路线在同一个页面里。
- **.apks 套装重签**：新增 `resignBundle`，把套装里的每个 split 单独去签名、对齐、重签，再原样打回 zip；非 APK 条目（metadata、icon）原样保留。

### 修复

- **提取 APK / APKS 后装不上**：提取只做了复制，包里还带着原开发者的 v1 文件与 Signing Block，系统校验必然失败。现在提取默认开启「提取后自动签名」：单 APK 先落缓存 → 去旧签名 → 对齐 → 用所选证书与方案签名 → 落到 Download；套装则逐个分片签好再打包成 .apks，导回去可以直接安装。
- **应用管理详情页新增「提取与签名」段**：开关、证书选择、V1/V2/V3 三枚方案片都在提取按钮上方，提取进度与结果文案会写清用了哪个证书、哪套方案、签了几个分片。
- **签名校验口径统一**：改用 apksig 的 `isVerifiedUsingV1/V2/V3Scheme` 直接读结果，不再靠错误码文本猜方案是否存在，V1 关闭时也不会误报「校验未通过」。

---

## 26H2-12.13.0（versionCode 86）

签名这一块的两个真根因都挖出来了，查看器图标换成一套手绘的，apktool 也进了内置终端。

### 修复

- **三档内置证书全都签不上**：根因有两个，叠在一起。其一是证书格式——`KeyStore.getInstance("PKCS12")` 在 Android 上读不了 JDK 17 keytool 生成的 PKCS12（PBES2 / AES-256 加密 + HMAC-SHA256 MAC），`ks.load()` 直接抛，三档证书一起死；现在内置三档全部改成随包的裸材料：PKCS#8 私钥 + X.509 证书，只走 `KeyFactory("RSA")`，任何 Android 版本都能读，keystore 解析只留给用户自带的证书。
- **签完就是装不上**：原来的「去旧签名 → 对齐」是两步，第一步用 `ZipOutputStream` 把整包重写了一遍，`resources.arsc` 被重新压缩；第二步对齐只能照抄压缩方式，于是 arsc 变成压缩型。targetSdk ≥ 30 的包在 Android 11+ 上要求 arsc 必须是存储型且落在 4 字节边界，违反就是 `INSTALL_PARSE_FAILED`——签名明明写进去了，装的时候照样失败。现在两步合成一步 `rebuild`：去签名、定压缩方式（arsc 与原本存储型条目一律 STORED）、按 0xD935 对齐块补位一次做完；回包（`zipDirectory`）走同一条规矩。桌面用 apksig 8.5.2 对 12.12.0 的包跑了完整链路：`verified=true v2=true v3=true`，arsc `method=0 dataOffset%4=0`。
- **错误信息不再吞掉**：读密钥失败时把真实异常文本带进结果，不再只有一句「无法读取密钥」。

### 新增

- **查看器专用图标 `ViewerIcons`**：18 枚手绘矢量（24×24、圆头线条），旋转左/右是两支反向圆弧箭头，翻转是虚线中轴加一对三角，适应窗口是四角内缩的画布框，原尺寸是四角标记加靶心，幻灯片是屏幕加播放三角，定时是表盘带指针，倍速是仪表弧加指针，循环是一对反向箭头，单曲循环多一个中心点，随机是交叉箭头，行号是点线组合，自动换行是折返钩，跳转行是箭头撞竖线，统计是三根高低柱，±10 秒是双箭头，参考线是网格，帧步进是竖线夹三角。
- **图标动效**：按下回弹带过冲，松手按动作类型补一段专属动画——旋转类朝对应方向甩 110° 再弹回，翻转类把图标瞬间镜像，适应窗口类先胀大再落回，倍速类歪一下，其余轻轻一跳；附触感反馈。动画只做视觉回报，动作立即生效。
- **长按提示**：顶栏与工具条的图标长按在命令条下沿浮一枚小标签，写明这个图标干什么，1.5 秒后自己淡出。
- **一个动作一张脸**：`iconForLabel` 重写，先匹配最长最具体的词（「向左旋转」优先于「旋转」），四个查看器里不再出现两个命令共用 Refresh 的情况；视频顶栏补上倍速与单集循环，音频顶栏补上倍速与循环模式。
- **apktool 进内置终端**：新增 `cli/ApkCli` 与 `TermApk`，`apktool` / `feapk` 两个命令铺在 `$HOME/bin`，靠 `app_process` 把本体 APK 当 classpath 直接跑，不装 Termux、不下载、不联网。子命令：`d`（解包 + 二进制 XML 解成可读文本）、`b`（目录打回 APK，顺带 4 字节对齐）、`sign`（内置三档证书或自备 p12，可选 V1/V2/V3）、`verify`、`strip`、`zipalign`、`info`。装不装由用户在改包流水线页的「内置终端工具」卡里自己决定，卸载就是删两个脚本。
- **如实标注能力边界**：`apktool d` 解出来的 XML 是文本，`apktool b` 是按目录原样打回，不做资源表重编——资源表重编要调 aapt2，官方只发 linux-x86_64 / win / mac 三份，Android ARM 上跑不起来。命令行帮助里直接写清这一点，不含糊。

---

## 26H2-12.13.1（versionCode 87）

这一版专治「点啥闪退啥」，并且把闪退从「两个字」变成「有完整堆栈可查」。

### 修复

- **大包读取把内存撑爆**：`ApkPack.certificates` 判断 v2/v3 签名块时用的是 `file.readBytes()`——整包读进内存。大型游戏包 1–2 GB，在这台机器 256 MB 的堆上必然 OOM，表现就是「点开签名页 / 属性页 / 证书页，随便点哪个按钮都闪退」。现在只按签名块自己的结构读那一段：先读末尾 24 字节拿 magic 与块大小，再按大小定位起点，只读块体，并给块体加 8 MB 上限。
- **点按钮起的协程会把整个应用带走**：界面里的 `rememberCoroutineScope()` 没有异常出口，一次文件操作抛异常就顺着主线程崩进程。新增 `rememberSafeScope()`，把界面层 17 处协程全部换过去——未捕获异常落到崩溃记录，页面继续可用；生命周期取消语义不变。
- **状态层兜底也留档**：`ExplorerState.scope` 的异常处理原来只弹信息条，现在同时写崩溃记录，能看出是哪次操作炸的。

### 新增

- **崩溃存证 `CrashCenter`**：未捕获异常写 `files/crash/时间-线程.txt`（含版本、版本号、厂商机型、Android 版本、ABI、完整堆栈），保留最近 12 份，老的 `files/last_crash.txt` 继续同步写。
- **关于 → 崩溃记录**：一张卡片直接看到最近一次崩溃的首行与完整堆栈（等宽字体、可滚动），三个按钮「查看堆栈 / 复制 / 清空」，复制出来的就是可直接贴给我定位的文本。
- **启动提示**：上次崩过的话，启动后信息条会提示去「关于 → 崩溃记录」取堆栈，不会再有「闪退但什么都没留下」。

---

## 26H2-12.14.0（versionCode 88）

终端里补了一整套 Windows 风格命令。名字照 Win11 的来，参数按 Android 的实际情况改过，不硬搬。

### 新增

- **`dir [/a] [/s] [路径]`**：目录在前、文件在后，文件带体积（B / KB / MB 三档），末尾给目录数与文件数；`/a` 连隐藏项，`/s` 递归。与 Windows 的差别是没有卷标行，也不搞千位分隔符——终端宽度不定，分隔符反而难对齐。
- **`where <命令…>`**：沿 `PATH` 找命令真身，命中几条列几条（`which` 只给第一条）。不认 `/r`：Android 上没有「整盘递归」这种概念。
- **`copy [/y] <源> <目标>` / `move [/y] <源> <目标>`**：目标是目录时把源塞进去，源是目录时整棵复制；覆盖前默认问一句，`/y` 才是不问。`move` 跨分区时自动退化成「复制 + 删除」并在输出里说清。
- **`del [/f] [/s] [/q] <文件…>`**：目录不加 `/s` 会拒绝，不会悄悄删整棵树；`/f` 先放开权限再删，`/q` 安静模式。
- **`attrib [/s] <路径…>`**：Windows 的 attrib 在这里对应 POSIX 权限位，直接给权限串、体积、修改时间。
- **`explorer [路径]`**：在 File Explorer 里定位对应 Windows 的 `explorer.exe`，走 `explorer.open_path` 深链。
- **`notepad <文件>`**：用内置文本编辑器直接打开；新增 `explorer.edit_path` 深链与 `MainActivity` 的 `pendingEditPath` 消费路径，带 `onNewIntent` / `onResume` 双重去重。
- **`ver`**：应用版本 + versionCode + Android 版本 + API + 机型 + 内核 + ABI；版本号在脚本落地时注入，不会写死成旧版本。
- **`tasklist` / `taskkill <PID|包名>`**：进程列表三列（PID / 用户 / 名称）；`taskkill` 纯数字按 PID 处理（`kill -9`），否则按包名处理（`am force-stop`），两种目标自动识别，不需要 `/IM` `/F` 这类开关。
- **`winhelp`**：把这十二条列成一张表，附带 `mklink`、`apktool`、`feapk` 的提示。

### 说明

脚本本体是 `assets/term/wincmds/*.sh`，落地时只替换 `@PKG@` 与 `@VERSION@` 两个占位符；总量几 KB、不涉及下载，所以和 `mklink` 一样随终端启动直接铺进 `$HOME/bin`，打开终端即可用，不需要像 Python / apktool 那样单独安装。

---

## 26H2-12.14.1（versionCode 89）

### 新图标

换成自家设计的图标：橙色文件夹，里面露出两张半透明纸页（一张暖白、一张天空蓝玻璃），正面压一道蓝色弧线。

- **自适应图标三层全部重做**。底色从原来的深蓝 `#1A3A57 → #08131F` 换成石墨渐变 `#151C25 → #05070B`，中心偏上叠一层天空蓝径向辉光——橙色是暖色、深色底才有对比，蓝底跟橙文件夹放一起会发脏。
- **前景改位图**。原来的前景是手写 vector，新图是位图素材，落地时按黑底抠图（四边洪水填充取背景连通域，再内缩 1px 高斯羽化），并对边缘做了反预乘，去掉黑边残留。输出 540×540，文件夹宽度占画布的 62.2%，落在自适应图标的安全区里，圆形/方形/方圆角遮罩下都不会切到实体内容。
- **单色层重画**：纸页剪影 + 文件夹本体合成一条路径，供 Android 13+ 主题图标使用，系统怎么染色都成立。
- **关于页**不再手叠「背景 drawable + 前景 drawable」两层（前景变位图后会出对齐缝），改为用预合成的圆角方块图 `ic_launcher_hero`，和桌面图标同一张脸。

---

## 26H2-12.14.2（versionCode 90）

### 修复：表格 / 演示文稿 / 文档 被当成文本打开

查看器一直在，问题出在**分派**这一步，两个闸门叠在一起把 OOXML 挡在了外面：

- **类型判断读的是 `entry.name`**。列表里的 entry 名字是完整的，但桌面快捷方式、别的应用甩进来的路径、归档里构造出来的 `FileEntry`，`name` 可能是不带扩展名的显示名。`isOfficePreviewable(name)` 取不到 `xlsx`，整条链就落到最后那条兜底分支进文本编辑器。
- **各分支用 `File.isFile` 当闸门**。文件在需要权限的目录里、或者路径还没落到真实文件时，这个判断为假，同样掉进兜底分支。

改法：

- 新增 `extensionOf(entry)`：**扩展名优先从 `path` 取**（path 永远是真文件名），取不出像样的（`content://` 这种）才退回 `name`。`openEntry` 整条链改成按扩展名分派，`entry.kind` 只作补充。
- 文件存在性判断换成 `isRegularFile`（`exists() && !isDirectory`），不再依赖 `isFile`。
- 兜底通道加**二进制拦截**：进编辑器前嗅前 4 KB，有 NUL 字节就当二进制。是 OOXML 的转给 Office 预览；其余的给提示「是二进制文件，右键打开方式可指定应用」，不再把压缩包 / 表格甩进编辑器出一屏乱码。用户自己从「打开方式 → 文本编辑器」点进来的仍照旧放行（`explicit = true`）。

### 顺带

- Office 支持范围从 6 个扩到 14 个：`dotx / dotm / xltx / xltm / potx / potm / ppsx / ppsm` 一并接住，模板和放映格式不再被挡回去。
- 「打开方式」里的内置项改成叫**表格查看器 / 演示文稿查看器 / 文档查看器**，按扩展名选图标，不再统一标成「Office 预览」。
- 查看器之间互斥：进 Office 预览会关掉文本编辑器，反之亦然，返回键不会退出一层旧查看器。

---

## 26H2-12.15.0（versionCode 91）

### 新增：地址栏左侧的「…」——打开的文件夹

横屏、且当前不在顶层目录时，面包屑左边会多出一个「…」。点开是一个按层级排的小面板：

- 上半段「打开的文件夹」：从「内部存储」一路列到当前目录，**当前项打勾且不可点**，其余点一下直接跳回那一层。层级列表按 path 现算，不是缓存，`..` 上去之后立刻是对的。
- 下半段「本次浏览」：这个标签页走过的文件夹（取历史栈里当前指针之前的部分，去重、最多 6 条），用来跳回「刚才那个目录」而不是祖辈。
- 竖屏不显示：横向空间不够，面包屑本身就要省地方。

### 新增：Android 17 彩蛋

关于页连点版本号 7 次进入（原版是系统设置里连点「Android 版本」3 次）。

- 一片星空里有一圈菱形星点，**按住拖动把点连起来**（也可以一颗一颗点，不强制一笔）。连线的描边是品红 + 外发光，每连上一颗给一次短振动。
- 连满整圈 → Android 17 徽章弹出：24 齿轮齿的品红外圈、深藏青内圈、绿色安卓头（两根天线、两个眼点、内部一段弧），上「ANDROID」下「17」，带阻尼弹簧回弹。
- **长按徽章点火**：按递增波形振动（模拟火箭点火），进入太空段落。
- 太空段落是个真能动的小游戏：按住屏幕任何位置即出现操纵杆，方向是推力方向、拖得越远推力越大；行星有引力（按平方反比算），右下角有速度 / 高度读数，轻着地（≤120 m/s）判定「已降落」，砸下去就重置。
- 所有图形都是自己画的矢量，没有取用 Google 的任何素材。

### 修复

- **压缩包里的文件打不开内置查看器**：以前解到 cache 后一律 `openExternally`，包里的 xlsx / docx / 图片全被甩到 WPS。现在解出来先分派给内置查看器，内置不接的格式才交给外部应用——和 Windows 11 双击压缩包内文件的行为一致。
- **彩蛋被整页盖住**：原来是按「编辑器那一层」插入的，从关于页点开会藏在 PageSlide 下面；现在提到所有覆盖层之上。
- **太空段落的 HUD 不刷新**：火箭对象是原地改字段，`mutableStateOf` 的结构相等策略不通知重组，速度 / 高度读数会僵在初始值；改为每帧读一次帧计数。

---

## 26H2-12.16.0（versionCode 92）

### 彩蛋换成 FE 自己的徽章

原来照搬了 Android 17 的「ANDROID / 17」字样，等于把别人的版本号挂在自己脸上。现在徽章讲自己的话：

- 齿轮齿外圈改成橙 → 珊瑚 → 品红的三段渐变（对应自家图标的橙色文件夹 + 蓝色弧线），28 齿，渐入时带 -18° 的轻微回正和阻尼弹簧。
- 内圈深藏青，正中间重画了自家图标：暖白纸页 + 半透明蓝纸页、橙色翻盖文件夹、两道蓝色弧线，全是路径绘制的矢量。
- 文案上「FILE EXPLORER」、下**运行时读到的版本号**（`AppVersion.name()` 取 `26H2-x.y.z`，截成 `x.y` 显示），升版自动跟着变，不再硬编码。
- 外圈加了一层随呼吸缩放的暖色光晕，静止时也不是一张死图。

### 星图测绘：五颗行星，各有各的引力

原来的太空段落只有一颗圆球，玩法就是「飞过去轻轻碰一下」，摸两次就没意思了。现在改成一张可以反复飞的小星图：

- **五颗行星**：Arcadia（绿色岩质，带卫星）、Ember（橙红熔岩）、Tessera（紫色，带卫星）、Halcyon（蓝色带环）、Vesper（沙金色气态巨星，带环 + 卫星）。距离、半径、配色各不相同，最小 230、最大 520，飞过去要真的算推力。
- **真实的引力叠加**：每颗行星都按软化过的平方反比拉扯飞船，靠近大行星会被明显吸过去，贴着地表时又不会数值爆炸；推力 460、重力系数 78，滑行手感是这个比例调出来的。
- **建模**：每颗行星都是「大气辉光 → 径向渐变本体（光源固定左上）→ 线性渐变夜面 → 表面细节 → 边缘亮线」五层叠加，气态巨星画六条横带，岩质行星按名字哈希随机撒九组环形山（暗坑 + 高光偏移），环用旋转椭圆 + 渐变描边，卫星沿倾斜轨道公转。
- **星云与星图标注**：三团低透明度星云按 0.25 视差跟着相机走；每颗行星底下有名字，测过的变成绿色「已测绘」，整张画面才像一张星图而不是小黑屋。
- **玩法目标**：五颗行星全部降落测绘算通关，HUD 显示速度 / 高度 / 最近行星名 / 测绘进度，右上角五个进度点。轻着地（≤150 m/s）算测绘成功，砸猛了会被弹开并给提示，落地后停 1.4 秒自动再起飞，不用跟地面较劲。
- **飞船与操纵杆**：机身改渐变填充 + 橙色描边 + 两片尾翼 + 蓝色舷窗，推进时喷一段随机抖动的三段渐变尾焰，身后留 26 点的渐隐尾迹；操纵杆从「一个圆点」升级成外环 + 内环 + 指示线 + 暖色光晕。
- 通关后弹一张「全星系测绘完成」，可以继续飞也可以退出，右下角常驻「重新开始 / 退出」。

### 修复

- 彩蛋里 `onSizeChanged` 重复触发会重排星点、把已连的进度清空；现在只在点数不对时重建。
- 星图名字标注的 `Paint` 原来每帧每颗行星各 new 一个（60 fps × 5 颗），改成 `remember` 一支复用，帧率不再被分配拖住。

---

## 26H2-12.17.0（versionCode 93）

### 彩蛋第三段整体重做：从「一颗球点一下」变成 SFS 式的入轨模拟

旧的太空段落只有一颗行星、一个固定尺寸的火箭和一次降落判定。这次按移动端航天模拟（SFS / Spaceflight Simulator）的思路整段重写，新的实现在 `ui/SpaceSim.kt`。

**七颗天体，半径真实比例**

| 天体 | 半径 | μ | 特点 |
|---|---|---|---|
| Terra | 6371 km | 398600 | 海洋、大陆、植被、云层、140 km 大气 |
| Luna | 1737 km | 4903 | 无大气，环形山 |
| Vesper | 6052 km | 324900 | 260 km 厚大气，无植被 |
| Ares | 3390 km | 42828 | 60 km 稀薄大气 |
| Pyra | 470 km | 62 | 小行星，几乎无引力 |
| Halcyon | 69911 km | 1.267e8 | 气态巨行星，细环 |
| Titanis | 58232 km | 3.793e7 | 气态巨行星，宽环 |

半径、引力参数取真实值。卫星轨道距离做了压缩——真距离（地月 38.4 万 km）手机上永远飞不到；压到 6.9 万 km 后，**卫星与母星之间仍有肉眼可见的大空隙**，不会再看起来像长在一起。

**地形、植被、云、大气、星环**

- 地形是五个八度的正弦叠加，波长按弧长算（382 km / 76 km / 16 km / 3.2 km / 0.64 km，振幅 5.5 km / 1.3 km / 0.32 km / 70 m / 18 m），所以贴地和轨道看到的是同一套地貌的不同尺度。
- 近地视角按屏幕位置反解经度取样 260 点重画地表轮廓，低于海平面的段填水色；缩放够近（>110 px/km）时沿地表种灌木和树。
- 从轨道看是整颗球：海洋底 + 大陆板块、按自转缓慢漂移的云团、固定左上光源的径向渐变、线性渐变的夜面、大气边缘辉光。气态巨行星没有大陆，改画深色条带斑。
- 星环分前环 / 后环两段绘制，用 `clipRect` 以圆心为界切开，环分成三段不同透明度的带，整体随倾角旋转，所以环会从球前面绕过去。
- 发射场：混凝土台 + 塔架 + 横撑 + 顶端红色障碍灯，只在缩放够大时绘制。

**真实火箭 + 发射场出生**

- 出生在 Terra 的一个陆地上（自动找一处海拔 0.6 km 以上的地面），机头朝外。
- 火箭按真实构型重画：整流罩锥、二级、级间段、一级、四片尾翼、发动机喷管、舷窗、橙色识别环，推进时有抖动的三段渐变尾焰。
- 右侧竖条是节气门（0–100%，按住拖动），竖条上方是引擎开关（点火 / 关机）。
- 底部六个 RCS 按钮：`↑ ↓ ← →` 平移 + `↺ ↻` 姿态旋转，按住持续生效，平移加速度 0.012 km/s²、旋转 1.5 rad/s。

**真的能入轨**

- 引力按真实 μ 逐天体叠加（软化过的平方反比），大气阻力只在天体大气层内按高度指数衰减。
- 主发动机 0.075 km/s²（约 7.6 g），满推力耗油 0.6%/s，满箱约 166 s / 12.5 km/s Δv，够打到低轨并留出机动余量。
- HUD 实时解算二体轨道根数：显示远地点 / 近地点，近地点高于地面即判定「已入轨」；画布上按椭圆参数画出整条轨道和近地点标记，起飞前就能看到这条轨迹会不会砸回地面。
- 右上角时间加速 ×1 / ×10 / ×100，用于跨天体转移；物理步长固定 20 ms，加速时自动细分，不会穿模。
- 落地限速 45 m/s，超出判坠毁并回滚到发射场；在 Terra 着陆会把推进剂加满。
- 相机缩放随高度连续变化（`900 / (1 + 22·alt)` px/km），近地看得到树和塔架，轨道上整颗球都在画面里。

---

## 26H2-12.18.0（versionCode 94）

### 物理：从「一条抛物线」变成能算的航天模拟

- **母恒星 Sol 进场**：真实半径 696340 km、μ = 1.327×10¹¹ km³/s²，参与引力叠加（在 Terra 表面约 2×10⁻⁵ km/s²，和真实量级一致），也是全场唯一光源。
- **变质量推进**：推力恒定 0.62 km/s²·t，加速度按 `T/m` 算，燃料烧掉后同样推力推得更狠——起飞 6.3 g，末段能到 40 g 以上。满箱 Δv 约 20 km/s。
- **两级构型**：一级干重 1.60 t、二级 1.02 t。燃料掉到 42% 以下时右上角出现「抛一级」，抛掉后干重下降、加速度立刻抬升。
- **大气模型**：密度按标高 `H = 0.105·大气厚度` 指数衰减，阻力 ∝ ρv²，同时按 ρv³ 积分气动加热；加热到 200% 结构解体。轨道速度再入会烧红但不会一秒炸成烟花（系数调过）。
- **落点坡度判定**：着陆不只看速度，还看落点局部坡度 `|dh/darc|`，超过 75% 判「站不住」坠毁。
- **RCS 有工质**：六向推进与姿态旋转共用一份 RCS 工质，落地 Terra 时和主推进剂一起加满。

### 画面：往电影感上做

- **母恒星**：三层日冕 + 白热光球 + 呼吸脉动 + 四向衍射星芒 + 沿「太阳→画面中心」排布的四个镜头光斑。它挂在天空穹顶上，方向由真实位置算，所以飞到哪都是同一个方向。
- **真实光照**：所有天体盘面的高光、夜面、云影、轮廓光都由「指向太阳的屏幕方向」算出来，不再是写死的左上角。行星有受光侧轮廓弧、海面镜面高光、云层投影偏移。
- **天空**：地平线雾带 + 太阳高度低时自动偏暖（日出日落色），大气越薄天空越黑。
- **星野**：190 颗星按温度分红白蓝三色，最亮的那批带十字星芒；三团低速漂移的星云铺底。
- **星环**：背光侧压暗，前环/后环按圆心切开，环有明显方向感。
- **火箭**：尾焰加了外层暖色辉光 + 白热内芯；再入时机头长出等离子锥（颜色随加热强度变）。
- **相机与收尾**：点火和坠毁有相机抖动，点火瞬间有一帧暖色闪白；全画面压一层暗角做电影感。
- **起飞烟柱**：1.2 km 以下开大车会在发射台喷出会扩散、会淡出的烟团。

---

## 26H2-12.19.0（versionCode 95）

### 进入彩蛋不再直落发射场：先总装，再转场

- 新增**总装测试厂房**：进第三段先出组装台，左侧是随构型实时重绘的箭体剖面（贮箱变长、发动机按 1/3/5 台排开、尾翼与涂装带跟着变），右侧是三段式选择 + 实时读数——起飞质量、起飞推重比、总 Δv、一级工作时间、入轨所需 9.2~9.6 km/s。推重比不足 1.12 提示「换更多发动机」，Δv 不足 9.0 提示「换更大的贮箱」，两条都满足才建议转场。
- 三档贮箱 18 / 25.7 / 34 t，三档发动机 MY-1 0.30、MY-3 0.42、MY-5 0.58 km/s²·t（干重 0.20 / 0.60 / 1.00 t）。按「转场发射」才进发射场，物理参数全部取自所选构型。

### 闪退与数值：这一节把上一版的错处逐条改掉

- **闪退兜底**：`drawScene` 外面包了 `try/catch`，画布内任何异常都不再带走整个进程，改为静止底色 + 左上角显示异常类名与消息（便于下次直接定位）；同时给 `drawScene` 加了数值守门——`x/y/vx/vy/angle/scale` 任一非有限或 `scale ≤ 0` 直接返回，不让 NaN 流进 Skia 路径（NaN 路径是原生崩溃，Kotlin 层抓不住）。
- **日心距与太阳引力（勘误）**：Sol 放在 (82 000 000, 57 000 000) km，实际日心距 9.99×10⁷ km ≈ **0.67 AU**，所以在 Terra 附近太阳引力是 1.33×10⁻⁵ km/s² = **13.3 mm/s²**，而不是 1 AU 处的 5.9 mm/s²。上一版写的「2×10⁻⁵ km/s²」是只按 x 分量算的 0.55 AU 结果，属于笔误。**本表距离一律非真实比例**（半径与 μ 是真实值）：不压缩的话地月 38.4 万 km、日地 1.5 亿 km 在手机上永远飞不到，霍曼转移也要 259 天。
- **推进与 Δv（勘误，最重要）**：上一版「推力 0.62、Δv 20 km/s、末段 40 g」是三个互不相容的数——20 km/s 只能靠非物理的高 ve 挤出来。现在改成真实量级：一级 ve **3.30 km/s**（Isp 336 s）、二级 **3.40 km/s**（Isp 347 s），两级质量比 34.4→8.7→1.6，**总 Δv 9.41 km/s**（一级 4.54 + 二级 4.87），和真实两级入轨的 9.2~9.6 km/s 同量级，不再声明「20 km/s 还能入轨」这种自相矛盾的话。
- **上升剖面同源（勘误）**：上一版「起飞 6.3 g、240 s 攒 13 km/s」是两个构型的数据混在一起。现在只有一个剖面：标准构型起飞推重比 **1.25**，一级 25.7 t 推进剂按 0.127 t/s 烧 **202 s** 燃尽，二级 5.1 t 按 0.035 t/s 烧 **144 s**，全程加速从 1.25 g 单调涨到 **4.9 g（一级末）/ 7.7 g（二级末）**，不再有 40 g 那一段。
- **抛一级（勘误）**：取消「燃料 42% 就能抛」。现在只有一级燃尽（剩余 ≤ 0.02 t）才出现「抛一级」按钮——白扔推进剂在物理上纯亏 Δv，不给这个口子；按钮出现时右侧状态栏同时报「Δv 剩余 x.xx km/s」。
- **大气标高（勘误）**：`H = 0.105×大气厚度` 的统一比例删掉，改成按天体给真实常数：**Terra 8.5 km、Vesper 15.9 km、Ares 11.1 km**。同样的再入速度在三个天体上的阻力与加热曲线从此完全不同，Ares 薄大气不会再「几乎不加热」。
- **气动加热（勘误）**：阈值不再是无锚点的 200%。以「200 km 圆轨道再入的 ρv³ 峰值 ≈ 17」为基准取 `HEAT_REF = 11.7`，于是标准再入峰值落在 **≈145%**，200% 解体意味着「明显更陡或更快的再入」，不同轨道高度的再入有可预期的差别。
- **着陆坡度（勘误）**：上限从 75%（37°）收到 **0.30（≈17°）**，介于真实着陆器 10~15° 与「游戏里得留点余量」之间。
- **HUD 口径**：推进剂改成显示吨位（`x.x t`）与剩余 Δv（km/s），不再显示会误导的百分比。

### 组装台与飞行界面的衔接

- 组装台沿用 Win11 深色底：竖向渐变 + 中央天空蓝径向辉光，`FluentButton` 的 Accent/Subtle 双态做选中态，读数行左右分栏（左标签右数值），配色与查看器、关于页同一套。
- 进飞行后 HUD、节流阀条、引擎开关、六向 RCS 全部不变；`FlightSim` 由 `SpaceSim` 按所选构型派生，退出按钮仍回到关于页。

---

## 26H2-12.20.0（versionCode 96）

### 这一版把太空段整个推倒重写

上一版的问题不是「参数不对」，而是三个设计错误：装配只能是三个预设、相机把箭体缩成一个像素、地面判定把推力吃掉了。逐条改。

### 1. 自由拼搭（总装厂房）

- 箭体改成**部件序列**：`小/中/大发动机`、`小/中/大贮箱`、`级间段`、`整流罩`、`RCS 模块`、`伞舱` 共 10 种，自下而上逐个叠加。点一下加到顶部，「撤销」退一个，「清空」清空，另有「默认」「轻型」两套模板。
- **级**由级间段自动切开：一段里所有贮箱供同一台发动机，抛级时整段连壳带箱一起掉。够得着的自由度和 SFS 一个思路：先决定要几级、每级几节贮箱、用多大发动机。
- 侧挂固体助推 0~4 枚、尾翼 0~4 片，各自独立步进。
- 实时读数：起飞质量、起飞推重比、总 Δv、级数、整箭长度；绿色=可用，橙色=不可用，并直接给出原因（「最底下没有发动机，点不着」「推重比 0.98，推力不够抬不起来」「总 Δv 8.82 km/s，入不了轨」）。
- 部件真实尺度（km / t）：大贮箱 32 m 高、36 t 推进剂、干重 2.8 t；大发动机 0.95 km/s²·t、ve 3.10 km/s。默认构型 118.5 t、推重比 1.37、**总 Δv 10.24 km/s**（一级 4.0 + 二级 6.2），够 9.2~9.6 km/s 的入轨需求。

### 2. 相机（火箭不再是像素点）

- 三档视图：**自动 / 箭体 / 行星**，外加 ±缩放（0.05×~4×）。自动档按高度在「箭体铺满」与「行星铺满」之间做对数插值——地面上箭体约 150 px 高，150 km 以上自动切到行星全景。
- 相机基准改成箭体实际长度（`150 px / 箭体 km`），抛级后箭体变短会自然推近，不再是固定 900/(1+alt×22) 那种和箭体尺寸无关的公式。

### 3. 推力不生效（上一版最要命的 bug）

- 根因：`integrate` 在「起落架压在地面」分支里比较推力与重力后**直接 return**，而点火时默认节流阀只有 0.6，推重比 0.75 < 1，于是永远走「压着不动」那条路，界面上却只显示了「点火」，没有任何提示。
- 现在：**引擎点火默认节流阀 100%**；推力不足时状态栏明写「推重比 0.75 < 1，推不上去：加发动机或减载」；HUD 常显推重比（<1 变橙）。
- 节流阀改成整块可拖可点的滑条（手指落点即设定值），显示百分比，不再是只能从底部抠的小条。

### 4. 材质（不再手搓色块）

- 新增两张随包贴图：`assets/tex/rocket_hull.png`（256×512 铝合金蒙皮，拼缝、铆钉列、橙色环带与天蓝细条）与 `assets/tex/pad_concrete.png`（256×256 混凝土坪）。
- 贮箱、整流罩、助推器都用 `drawImage` 铺真贴图，再叠横向明暗渐变模拟圆柱受光；发动机喷管用金属竖向渐变 + 高光边；尾翼双层描边。
- 发射坪换成混凝土贴图，按 `0.22 km × 0.045 km` 的世界尺寸贴在发射点位。
- 贴图缺失时自动回退到纯色绘制，不会白屏。

### 5. 物理与判定

- 多级独立推进剂：每级一个 `stageFuel`，按 `T/ve` 烧，本级烧空才允许抛级（`canSeparate`），抛级后干重立刻下降、加速度跳升。
- 助推器单独一份工质（2.6 km/s 固体的 ve），燃尽自动抛掉并提示。
- 地面判定改成「径向推力 > 重力 ×1.004 才离架」，否则老实压着并给原因，不再静默吞推力。
- 再入加热、落点坡度 0.30、着陆限速 45 m/s 沿用 12.19.0 的口径。

### 已知边界

- 级间段只能切级，不能做「并联捆扎」（侧挂只有固体助推一种），也不支持整流罩内塞多颗载荷。
- 贴图是程序生成的平铺图，不是 PBR 材质；受光仍是屏幕空间渐变近似，没有真法线。

---

## 26H2-12.20.1（versionCode 97）

### 删除提速：从「搬字节」改成「改元数据」

上一版的回收站落在 `files/recycle`（/data 分区），而被删的文件基本都在 /storage/emulated/0。两个不同的文件系统，`renameTo` 必然失败，于是每个文件都走「整份复制 + 删除原件」——27 个文件 499 MB 就要搬 499 MB 的字节，慢的不是算法，是数据流。

- **回收站跟着源文件走**：新增按卷分仓。删 /storage/emulated/0 下的东西就落 `/.fe-trash`，删 SD 卡的就落 `/storage/XXXX/.fe-trash`，删 /data 下的就落应用内 `files/recycle`。同卷 renameTo 是纯元数据操作。
- **实测（本机 500 MB / 27 个文件）**：同卷 rename 全部完成 **0.7 ms**；8 KB 缓冲整份复制 **552 ms**；两者差约 **790 倍**。手机 UFS 上跨卷复制 500 MB 还要慢得多（通常 3~8 s），所以这一版的删除基本是「瞬间消失，进度条一闪而过」。
- **体积不再重复统计**：`trash()` 新增 `sizeHint`，直接吃列表里已经算好的 `FileEntry.size`，不再为每个条目把整棵树走一遍（目录大的时候这一步本身就要几十毫秒）。
- **跨卷兜底也提速**：仍然走复制，但复制从 8 KB 的 `copyTo` 换成 `FileChannel.transferTo`（Linux 上 sendfile，零拷贝，8 MB 一块），实测在同盘大文件上把系统调用次数从 6 万级降到两位数。
- **`.fe-trash` 是点开头的隐藏目录**，默认列表不显示（`showHidden=false` 时被过滤），和 MT 的 `.mt` 一个思路。没有 MANAGE_EXTERNAL_STORAGE 时 `mkdirs` 会失败，自动回退到应用内仓库并保持旧行为。
- 还原同样受益：payload 与原路径同卷，`renameTo` 直接搬回去。

### 边界

- 回收站现在分散在多个卷上，`list()` 会遍历所有已知仓库（应用内 + 每个外置卷根）。卸载应用时 `.fe-trash` 里的条目不会被系统清掉，需要先清空回收站。
- 部分 ROM 会给存储根目录加写保护，此时 `.fe-trash` 建不出来，只能退回跨卷复制。

---

## 26H2-12.21.0（versionCode 98）

### 彩蛋第三段换回仿系统彩蛋

按你的要求把太空小游戏整段拆掉：`ui/SpaceSim.kt`（2101 行）、`assets/tex/` 两张蒙皮贴图连同引用一并不再打包。第三段当时先换成了 `ui/EggRocket.kt`，后在 12.21.2 更新为 12.16.0 的「摇杆航行」版（详见下节），`EggRocket.kt` 已删。前两段（连星、长按徽章）原样保留。

### PDF 查看器重写

`ui/PdfViewerScreen.kt` 整体重写，旧的「只留当前页一张位图」的做法换成带 LRU 的位图仓库（`PdfPages`，页面 4 张、缩略图 40 张，pdfium 渲染串在一把 Mutex 上，它本来就不是线程安全的）。

- **更清**：页面按屏幕宽度 ×1.45 渲染（上限 1600 px 宽），捏合放到 4 倍仍然是清的；位图用 `drawBitmap` + `isFilterBitmap` 双线性缩放，不做二次采样。
- **内嵌图片**：渲染走 pdfium 整页绘制，图片本来就随页面一起出图；这次把渲染宽度提上去，扫描件、图册里的照片才不是糊的。
- **明暗两套**：`ColorMatrix` 反相滤镜直接叠在绘制时（不重新渲染），白底变深底、黑字变浅字，切一次是瞬间的事。
- **两种版式**：单列（` VerticalPager / HorizontalPager`，上下翻或左右翻随时切）+ 双列（`LazyColumn`，两页一行竖向连读）。
- **预览栏**：左侧缩略图列。点任意缩略图 → 该页选中并把预览栏撑满（296 dp 宽的大预览 + 上一页/下一页），再点大图收回缩略图列；宽度用 `animateDpAsState(tween(260))` 过。
- **收起不再动设置**：关预览栏只是把它从左侧滑出去，右上角浮出一枚半透明小按钮（`AnimatedVisibility` 淡入 + 侧滑），点一下又滑回来。原来那套「关掉就写进设置」的开关已经删了。
- 密码框、错误重试、文档属性、跳转页码、缩放百分比全部保留；加载动画换成自绘的 `PdfSpinner`，不再用 `CircularProgressIndicator`。

### 视频查看器：全屏 + 去 M3

- **全屏播放**：底部命令条与顶栏新增「全屏」。进全屏后 `WindowInsetsControllerCompat` 收掉系统栏，顶栏与底部面板整体让位给画面；点一下浮出最薄的一层控制（进度、播放/暂停、静音、退出全屏），再点一下收回去。离开页面自动还原系统栏。
- **去掉 M3**：删掉 `material3.Icon / Slider / SliderDefaults` 三个 import。新增 `ui/FluentSeekBar.kt`（细轨 3 dp + 圆滑块 + 按下高亮，`awaitEachGesture` 自己算位置，拖动即时定位、松手提交），视频进度条与音频页进度条都换过去了；音频页那枚 72 dp 的音符从 `Icon` 换成 `Image(rememberVectorPainter(...))` + `ColorFilter.tint`。现在播放器里没有一处 M3 组件。

### 边界

- 双列版式不做捏合缩放（两页并排时放大只会把另一页挤出屏幕），需要放大时切回单列。
- PDF 页面位图从表里移除时不主动 `recycle`，交给 GC；这是为了避免「还在画的那一帧位图被回收」导致的崩溃，代价是内存峰值比逐张 recycle 高一点。

---

## 26H2-12.21.1（versionCode 99）

### 播放器从「页面里的 ExoPlayer」改成「进程级播放器」

以前每个播放器都自己的 `rememberPlayer(file)`，页面一销毁 `onDispose` 就 `release()`，声音跟着断——这就是播放器没法后台跑的根本原因。

- **`playback/AudioPlayback.kt`**：一个进程级单例，持有唯一的 ExoPlayer、播放列表和一份 `AudioState` 快照（标题、专辑、进度、时长、倍速、循环、随机、错误）。界面、悬浮条、通知全读这份快照，谁也不用直接碰 ExoPlayer。
- 播放列表一次性 `setMediaItems` 交给 ExoPlayer 自己续播，`onMediaItemTransition` 回来更新当前曲；换曲、上一首、下一首、进度条、倍速、循环、随机都走这一个入口。
- 退出音乐页不释放播放器，回到页面是无缝接上的（进度条接着走，不会跳回 0）。

### 音乐页重做：卡片式，不再整屏铺封面

- 中间一张 `widthIn(max = 520.dp)`、16 dp 圆角的卡片：封面缩到 88/104 dp 贴在左侧，右边曲名两行 + 专辑/艺人 + 格式与大小，下面是进度条、时间、五个控件（上一首 / −10 秒 / 播放 / +10 秒 / 下一首），底部一行「悬浮窗 · 播放列表 · 播放状态」。
- 小屏放不下时卡片内部可滚动，不再把按钮挤出屏幕。
- 顶栏与命令条仍是查看器那一套（倍速 / 循环 / 随机 / 睡眠定时 / 悬浮窗 / 用其他应用打开），播放列表从底部浮起。

### 后台播放 + 桌面悬浮条

- **`playback/AudioFloatService.kt`**：`foregroundServiceType="mediaPlayback"` 的前台服务，进音乐页就拉起，所以切到别的应用、锁屏，声音都在；通知栏带上一首 / 播放暂停 / 下一首 / 关闭，点通知回到应用。
- **悬浮条**：点「悬浮窗」把当前播放缩成一枚 300 dp 左右的深色小条挂到桌面（`TYPE_APPLICATION_OVERLAY`），内容是封面占位、曲名、播放/暂停、上一首、下一首、关闭，底部一条 2 dp 的自绘进度线。整条可拖，松手记住坐标。
- **关闭即停播**：点悬浮条上的 ×，`AudioPlayback.stop()` 释放播放器、撤掉悬浮条、结束服务，通知一起消失。
- 从最近任务把应用划掉也会停（`onTaskRemoved` 直接收摊），符合「不划掉就一直放」。
- 没授予「显示在其他应用上层」时不会硬弹失败：点悬浮窗改成跳系统授权页并提示原因。
- 看视频时自动把后台音乐按下去，避免两路声音叠在一起。

### PDF 双列改成「一整张跨页」

原来双列是 `LazyColumn` 里塞两列页各自渲染，缩放对不上、两页各缩各的。现在把左右两页按同一个缩放因子合成一张「跨页纸」：

- 双列也是 `VerticalPager`，一屏就是一整张跨页（spread），页数按 `ceil(n/2)` 算；上下滑动翻的是跨页，不是单页。
- `SpreadCanvas` 以「两页宽度 + 8 dp 中缝」为一个单位算 fit，缩放和位移作用在整个跨页上，中缝、外框阴影都是一层。
- 双列现在和单列一样能捏合缩放、放大后单指拖动画面；只有一页的末张跨页按单位置左对齐。
- 页码提示改成「第 X–Y / N 页」，与跨页一致。

### 边界

- 悬浮条要系统「显示在其他应用上层」权限，部分 ROM 还要求「后台弹出界面」；没给就只有通知、没有桌面小条，播放本身不受影响。
- 前台服务常驻意味着通知栏会一直有一条；这是后台播放的必要代价，不是可以关掉的开关。


---

## 26H2-12.21.2（versionCode 100）

### 彩蛋第三段恢复成 12.16.0 的摇杆航行

上一版我把第三段做成了「按住屏幕点火」的单键小火箭，这个不是你要的东西——你要的是 12.16.0 那套摇杆。

- 从 `File-Explorer-26H2-12.16.0-source.zip` 里取回整份 `ui/Android17Egg.kt`（947 行），第三段是其中的 `SpaceVoyage`：屏幕任意处按下即生成摇杆底座，拖动给推力方向与力度，松手归零；飞船带尾迹、姿态跟随推矢量，五颗行星（Arcadia / Ember / Tessera / Halcyon / Vesper）带光环与大气层，飞近自动「勘测」计数，全部勘测完给收尾提示。重力 78、推力上限 460，与当时的参数一致，没做任何「优化」。
- 连星与长按徽章两段和当时逐字一致（对比过 12.16.0 与 12.21.1 的 87–235 行，只有 stage 2 那一行不同）。
- 12.21.0 新写的 `ui/EggRocket.kt` 删除，工程里再无引用。

---

## 26H2-12.21.3（versionCode 101）

### 应用私有目录

侧边栏新增一组「应用私有目录」，思路和 MT 的「添加 → 应用私有目录」一样：从已安装应用里挑一个，把它被系统藏起来的那份数据目录挂到侧栏，点开直接浏览。

- **`core/PrivateDirs.kt`**：条目按「包名 / 应用名 / 路径」三列存进独立 prefs，重启后还在；增删都走同一份列表，重复添加会被拦下。
- **`ui/PrivateDirDialog.kt`**：搜索框（应用名或包名都能搜）、「仅用户应用 / 含系统应用」切换、每行真实应用图标 + 名称 + 包名，选中后按钮才亮；已经在侧栏的条目直接标「已在侧边栏」，不会重复加。
- **两个目标位置**，权限模型不一样，界面上分开列：
  - `/storage/emulated/0/Android/data/<包名>`（外部私有目录）：Android 11+ 第三方应用也读不到，但 shell 身份可以，**Root 或 Shizuku 都行**；
  - `/data/data/<包名>`（应用内部数据）：SELinux 挡着，**只有 Root 能进**，没 root 时这个按钮置灰并写明「需 Root」。
- 对话框顶部直接写当前通道：「已获得 Root …」「已连接 Shizuku：只能读外部私有目录」「既没有 Root 也没有 Shizuku：能添加条目，但目录内容读不出来」。
- 侧栏条目是锁形图标 + 应用名，尾部 × 移除；点进去若当前没有对应权限，地址栏会照常跳过去并在底部状态栏说明原因（`/data/data` 要 Root 模式重启，`/Android/data` 要 Root 或 Shizuku），不会静默显示一个空文件夹。
- 读取走的还是原来那套通道：`FileRepository` 在目录不可读时自动回退到 `RootShell`，无 root 再回退到 `ShizukuShell`，所以加进来的目录和普通目录一样能复制、删除、压缩。

### 边界

- `/Android/data` 能不能读取决于系统版本与存储模型：Android 11+ 对第三方应用关闭了这个目录，要靠 Root 或 Shizuku；Android 10 及更早、应用走 legacy 存储时普通应用也能直接读。所以「没有 Root 也能用」在旧机型上成立，在新机型上不成立，和 MT 的表现一致。
- `/data/data` 里的文件被 root 通道读写时受 SELinux 上下文约束，个别应用（如带 FBE 加密的用户数据）即使 root 也只能看到加密块。

## 26H2-12.24.0（versionCode 109）

- **小部件整体重做（12.23.0 那批不合格）**：原来按百分比硬摆坐标、位图按 MIN 尺寸渲染，结果是文字互压、字号被拉糊、桌面上放大整张图直接拉伸。这次三条一起改。
  - **排版换成测量式**：`WidgetPainter` 内部改成一套 `Sheet` 排版器，文字先量宽、按实测行高逐行往下排；放不下就按「丢次要行 → 缩字号（最低 55%）→ 省略号」降级。任何长宽比都不再出现文字压文字，横卡竖卡通吃。
  - **按最大尺寸渲染**：`draw()` 取 `OPTION_APPWIDGET_MIN_WIDTH/MAX_WIDTH` 与高度两组里的较大值来画位图，再按总像素封顶（≈125 万像素，避免 RemoteViews 走 Binder 时过大）。桌面上只会缩小显示，不会把字放大糊掉；`onAppWidgetOptionsChanged` 仍然按新尺寸重画。
  - **版式重新设计**：底色改深色渐变卡（#212127 → #16161A）+ 极细描边；浅色卡改白→#F1F2F6 渐变；终端卡单独一套黑底青字。进度条、圆环都改成圆头描边，圆环内部只有百分比与一行已用量，按行高居中。
  - **铺满高度**：底行、进度条、脚注按剩余空间钉到底部（进度条、大字、时钟、硬盘、此电脑），图例与柱状行距随卡片高度摊开，不再全挤在上半截、下半截留一片空白。
  - **字体分工**：数字用等宽（tabular 感），中文标签一律正文字体，避免等宽字体渲染中文时回退成怪字形。
  - **14 张预览图按新设计重画**，小部件选择器里看到的就是实际长相。

---

## 26H2-12.23.1（versionCode 108）

- **搜索框打一个字断一次（根因修复）**：`ExplorerScreen` 里那个「弹层关掉后把焦点还回文件区」的 `LaunchedEffect`，key 里带了 `active.searching`。每敲一个字符 `search()` 都会把 `searching` 先置 true、搜完再置 false，于是这个 effect 一字符重启两次，每次都 `bodyFocus.requestFocus()`，焦点从搜索框被拽走、IME 随即收起，用户只能再点一次输入框。
  - 现在这个 effect 只跟 `dialog / contextMenu / busy` 走，不再跟搜索状态。
  - 另外加了一条硬约束：`FluentTextBox` 新增 `onFocusChange` 回调，地址栏与搜索框把「正在输入」报给根组合；任何自动补焦点的路径（首次进入的 240ms 补焦、弹层关闭回焦）在文本框有焦点时一律跳过，从机制上杜绝抢焦点。
- 地址栏的路径编辑框同样接入这条约束，输入路径时也不会被打断。

---

## 26H2-12.23.0（versionCode 107）

- **14 套桌面小部件**：`widget/StorageWidgets.kt` 用 Canvas 直接画整张位图塞进 RemoteViews，所以 14 套样式共用一份 `widget_frame.xml`（只有一张 ImageView），不必为每套写一份布局。
  - 圆环 · 深色 / 圆环 · 浅色：中心百分比 + 已用量，深浅两版随壁纸挑。
  - 进度条 / 此电脑：Windows 磁盘条与资源管理器「此电脑」卡片的排版。
  - 构成 / 类型柱：一条分段条按图片 / 视频 / 音频 / 文档 / 其他拆开，另一套改成横排柱状。
  - 大字 / 终端 / 极简：可用空间数字由大到小，终端那套用等宽字与细框，极简那套只有一条线和一行英文。
  - 双卷 / 硬盘：内部存储与存储卡各占一条；硬盘那套把占用画成盘身的填充。
  - 点阵：96 格点阵，一格约 1%，快满的格子转橙色。
  - 玻璃 / 时钟：高透玻璃卡配圆环；时钟卡是数字时钟 + 一条存储进度。
- **尺寸自适应**：`onAppWidgetOptionsChanged` 按系统给的最小宽高乘 density 重画，桌面上拉大不会变成糊掉的拉伸图，位图上下限 180–1200 px。
- **点击进应用**：每张卡的点击都是 `PendingIntent` 打开 FE 主界面。
- **刷新策略**：`updatePeriodMillis` 30 分钟做兜底；冷启动与退到后台各在后台线程强制重算一次（`WidgetRefresher.refresh`），StatFs 与 MediaStore 分类求和不占主线程。
- **时钟真的会走**：系统周期更新最短 30 分钟，所以 `ClockWidget` 自己挂一分钟一次的 `setInexactRepeating` 闹钟，`onDisabled` 里取消，不会在桌面上留下一个停摆的时钟。
- **预览图**：14 张 `drawable-nodpi/widget_preview_*.png` 进 `previewImage`，在小部件选择器里直接看得出样式，不用挨个拖到桌面试。

---

## 26H2-12.22.2（versionCode 106）

### 音乐文件用封面当图标

- `Thumbnails` 新增音频分支：`MediaMetadataRetriever.embeddedPicture`（ID3 APIC / FLAC picture / MP4 covr 通吃）取出内嵌封面，按行尺寸降采样后进同一套 LruCache；没有封面才回退通用音符图标。
- `FileTypeIcon` 的缩略图通道把 `IconKind.Audio` 也纳进来，所以列表、详细信息、多选摘要、选择文件界面里音乐文件都是封面本身。播放页原本就是「有封面用封面、没有才画音符」，两条路径现在同一份解码逻辑。

### 音乐悬浮窗改成小球

- 收起态是 56dp 圆球：底色 + 一圈播放进度弧 + 中间封面（无封面画音符）；点球展开成 268dp 卡片（封面块 + 标题 + 上一首/播放/下一首/收起/关闭），点卡片上的收起按钮缩回球。
- 去掉了 `FLAG_LAYOUT_NO_LIMITS`——那个标志允许窗口画到状态栏和屏幕外边，就是之前「穿模」的原因；两种形态各自按真实尺寸设定窗口宽高（球 56×56、卡片 268×wrap），拖动后按屏幕尺寸夹住坐标，不会被裁掉也不会跑到屏幕外。
- 球和卡片共用一个拖动实现：位移超过 6dp 才算拖，否则当点击处理；坐标照旧写进 prefs。

### PDF 查看器

- **顶栏被页盖住**：`Canvas` 画 `drawBitmap` 时不受布局边界约束，放大后整张页面画到了工具栏上。给主内容区和三处画布（单页 / 跨页 / 缩略图）都加了 `clipToBounds()`，现在怎么缩放都不会越界。
- **双列内存翻倍导致闪退**：之前双列是把两页都按 1.45 屏宽渲染再拼一张跨页纸，单张位图面积顶四页。改为双列时每页按 0.62 屏宽渲染（`perPageWidth` 随版式重建 `PdfPages`），内存回到单页量级；`OutOfMemoryError` 单独接住，提示换双列或外部应用，不再直接闪退。
- **双列缩放位移错乱**：平移上限原来按 `viewport × (zoom−1)/2` 估，与实际内容尺寸无关；现在按内容真实超出量收敛（`(w − viewport)/2`），竖版页面放大后不会拖出一片空白，两页也始终以跨页纸整体移动。
- **操作**：双击在 1× / 2× 之间切换；工具栏补了放大 / 缩小两个按钮，缩到 1× 自动回正，缩放比按钮直接显示百分比可点回适配。

---

## 26H2-12.22.1（versionCode 105）

### 列表里的图片 / 视频终于不是通用图标了

- `FileTypeIcon` 出缩略图的门槛从 32dp 降到 14dp：详细信息（18dp）、列表（16dp）、多选摘要、系统「选择文件」界面里，图片和视频都直接出画面，不再是一律的文档图标。
- 缩略图仍走 `Thumbnails`（图片 `BitmapFactory` 降采样、视频 `MediaMetadataRetriever` 抓帧、24MB LruCache），小尺寸解码更省内存；解码失败照旧回退类型图标。

### 侧栏「应用私有目录」

- **分组可折叠**：标题带箭头，点了收起只留「应用私有目录（N）」，展开状态记进 prefs，重开应用保持原样。
- **显示来源应用**：条目先用 provider 的 authority 反查包名（`resolveContentProvider`），再取该应用的图标和应用名做首行；拿不到才退回锁形图标。编号和目录名放第二行。
- **自定义标签**：管理对话框里可以给条目写一个标签（例如「微信」），显示成首行右侧的小胶囊；存进条目记录，重启不丢。
- 管理对话框补上标签输入框，按钮拆成 移除 / 保存标签 / 重新授权。

---

## 26H2-12.22.0（versionCode 104）

### 应用私有目录：整条重做成 SAF

上一版是「还原真实路径再按 File 读」，方向就错了：路径不是我们的，读了也不算数。这一版按 SAF 的规矩重写，`PrivateDirs` / `PrivateDirDialog` 两个文件删掉。

- **只持有 URI**：新增 `core/SafDirs.kt`，条目模型是 `(编号, treeUri, 显示名, 添加时间, 是否可写)`。编号是 MT 那种四位-四位（`7997-7F4E`），只在本应用内唯一，不拼进 `/storage`，任何环节都不把 tree URI 当路径用。
- **授权**：`ACTION_OPEN_DOCUMENT_TREE` 发起时不带 `EXTRA_INITIAL_URI` 乱指定位置；回包里读 `data.flags` 判断真实读写能力，只授读就只申请读的持久化（`takePersist(uri, canWrite)`），避免某些提供器直接抛 `SecurityException`。
- **浏览**：`DocumentFile.fromTreeUri` 起手，按相对路径逐层 `findFile` 下钻；列表项走 `listFiles()` 的 `name/length/lastModified/canRead`，不触碰 `java.io.File`。
- **打开文件**：经 `ContentResolver.openInputStream` 落到 `cacheDir/saf/<编号>/<相对路径>`，命中（大小+时间一致）不再重复复制，然后交给现有查看器。
- **写操作**：新建文件夹 / 新建文本 / 重命名 / 删除全部走 `DocumentFile.createDirectory() / createFile() / renameTo() / delete()`，失败按「提供器不允许」如实报。
- **互拷**：SAF ↔ 本机存储走流式读写（目录递归、同名自动加 `(2)`）；SAF ↔ SAF、SAF 内的剪切一律明确拒绝，不假装能搬。
- **失效与异常分状态**：每次点开先查 `persistedUriPermissions`——授权没了显示「授权已失效，请重新添加」并说明常见原因（应用卸载/清数据/换提供器/被系统撤销）；提供器没返回目录显示「先打开那个应用一次再刷新」；不闪退、不说文件消失。
- **侧栏**：条目显示编号 + 应用名（失效时名字后跟「授权已失效」），右侧「⋯」进管理：**重新授权**（重选目录，续上持久授权，编号不变）与 **移除**（`releasePersistableUriPermission` + 删记录，不动文件）。
- **面包屑/标签**：SAF 路径显示为「应用名 › 子目录…」，地址栏不再出现 `saf://`；在这个目录里搜索会明确说不支持（提供器只能逐层列，没法全盘扫）。
- **保留** `FeDocumentsProvider`：它是 FE 自己对外提供的目录源（`/Android/data`，有 root 时多挂 `/data/data`），在系统选择器里以「File Explorer」出现，属于可用来源之一，不再是私有目录功能的唯一入口。

---

## 26H2-12.21.5（versionCode 103）

### 应用私有目录：能读的就能进，读不进的直说

- **可读性改为实测**：`PrivateDirs.readable()` 不再只看「有没有 Root / Shizuku」。先按本进程直接试列目录——Android 10 及更早走 legacy 存储时，普通应用本来就能读 `/Android/data/<pkg>`，这正是 MT 在老机型上不 root 也能用的原因。列不出来才退到 Root / Shizuku 身份。
- **侧栏条目加来源标记**：每条私有目录后面跟「内部」或「外部」，颜色随可读性变化（可读=次级色，不可读=强调色），一眼能看出这一条指向 `/data/data` 还是 `/Android/data`。
- **打不开时不再静默空列表**：改为弹「这个目录暂时进不去」，正文写清 `/data/data` 是 0700 + 独立 uid + SELinux 单独限制，任何第三方应用（含 MT）在没有 Root 的机器上都读不到；按钮「去设置里开 Root 模式」直达设置。外部目录则提示 Android 11 起才需要 Root / Shizuku。
- **对话框里选「内部数据 data/data」不再是死按钮**：无 Root 时点确认不会再加一条点开是空的条目，而是直接弹出上面那份说明。
- **外部目录可读性按选中应用实测**：对话框底部「不可读」标记改由 `externalData(选中包名)` 现场探测，避免在能读的机器上误报。

### 位置

- 侧栏顺序固定为 快速访问 → 已固定 → **应用私有目录** → 工具 → 可移动存储 → 网络位置 → 插件 → 此电脑，私有目录恒在「内部存储」那一栏的上面。

---

## 26H2-12.21.4（versionCode 102）

### 应用私有目录：改成 MT 那条路

上一版自己弹一个应用列表，这不叫「跳转系统文件管理器」。这一版把入口交给系统的目录选择器：

- **`FeDocumentsProvider` 挂出「应用私有目录」根**：`fe_appdata` → `/storage/emulated/0/Android/data`，标题「应用私有目录」，摘要 `/Android/data · 各应用的外置私有目录`；有 Root 时再挂 `fe_datadata` → `/data/data`，摘要写明需要 Root。系统「文件」侧栏里会像其他第三方 provider 一样出现这一项，点进去就是各应用的数据目录，能一层层点。
- **侧栏「添加应用私有目录」直接拉起 `ACTION_OPEN_DOCUMENT_TREE`**，`EXTRA_INITIAL_URI` 指向上面那个根，开局就停在 `Android/data`，不用自己找。
- **选完回来反解真实路径**：`getTreeDocumentId` → `fe_appdata:<rel>` 用 `FeDocumentsProvider.pathOf` 拼回绝对路径；不是本应用 provider 的树交给 `UriPaths.toPath` 走 documentId / MediaStore 两级解析。解析出来的包名走 `PrivateDirs.packageOf`，应用名走 `PrivateDirs.labelOf`，`takePersist` 持久化授权后加进侧栏并直接跳过去。
- 选到的不是应用数据目录（比如随便选了个 Download）会明确提示，不硬塞进侧栏。
- 原来的应用列表保留成「按应用挑选」，给不想翻目录的场景用；对话框顶部新增主按钮「用系统文件管理器选择」，同样进选择器。

### 修正

- 12.21.3 里写「MT 在没 Root 没 Shizuku 时也一样读不出来」是错的：MT 走的是自有 DocumentsProvider + legacy 存储，Android 10 及更早的机器上普通应用就能读 `/Android/data`。文档已按真实机制改写。


---

## 26H2-12.26.0（versionCode 112）

### 表格文件又被当文本打开的回归

上一轮重写扩展名表时，`officePreviewExtensions` 只剩 OOXML 家族，`csv / tsv` 掉出了 Office 路由。图标系统仍把 csv 认成 Excel（`EXCEL_EXT` 里有 csv），于是出现「图标是表格、点开是文本编辑器」。

- **新增 `CsvParser`**：把分隔符文本解析成和 XLSX 同一套 `XlsxWorkbook` 模型，直接复用工作簿查看器。支持引号包裹（`""` 转义、字段内换行）、`,` / `;` / Tab 自动识别、`TextCodec` 编码探测与 BOM、数字识别（千分位 / 百分号 / 货币符）右对齐、列宽估算；上限 20000 行 × 512 列，超出在表名后标「（已截断）」。
- **三处入口一次补齐**：双击分派（`openEntry`）、右键「打开方式 → 表格查看器（内置）」、以及编辑器遇到 csv 时的内部转发。以前只有第一处能进表格，后两处仍会落到文本编辑器。
- 表头副标题区分「表格 · N 行 × M 列」与「分隔符文本表格」。

### PPTX 查看器重做

从「左右翻页 + 底部两个按钮」扩到完整的演示查看器，渲染器拆到 `ui/PptxViewerScreen.kt`。

- **缩略图侧栏**：左侧可展开，按原始比例画每页色块缩略图，点击跳页，当前页高亮并自动滚动到可视区。
- **缩放**：双指缩放 1~4 倍、双指拖动平移，工具条有缩小 / 放大 / 适应窗口，超过 1 倍才允许平移，翻页自动复位。
- **整屏放映**：隐藏全部界面元素、黑底铺满，点击左 / 右三分区上一页 / 下一页，右上角悬浮画笔与退出按钮。
- **画笔**：8 个预设色 + 颜色表（HSL 色相条 + 垂直饱和度，实时取色）、三档笔粗（2 / 4 / 8）、撤销、清除本页。笔迹按幻灯片归一化 0~1 坐标存，缩放、换页、旋转方向都不漂移；笔迹留在本页的内存里，换页再回来仍在。
- **底部页码滑杆**：拖动直接跳页，比连点箭头快。
- **解析器补面**：渐变填充取中间色标（不再整块丢失）、形状的图片填充（`spPr/blipFill`）、整页背景图（`p:bg` 的 blipFill）、表格 `a:tbl`（按 `gridCol` / `tr@h` 比例还原行列，单元格文字最多 4 行省略）、`lnSpc` 行距、`normAutofit` 字号缩放、`anchor=b` 底对齐，以及三角形 / 菱形 / 箭头 / 五角星的几何绘制。旋转角（`xfrm@rot`）也按 1/60000 度还原。
- 仍不做的：动画、切换效果、SmartArt、图表。

### 音乐播放器去 Material 味

- 中央播放 / 暂停按钮从「填充强调色圆钮」换成 Fluent 主操作按钮：10dp 圆角实心强调蓝、顶部 46% 内高光、hover 提亮、按下变深并 0.96 回弹、1dp 白色细描边。新增 `FluentAccentIconButton`（`fluent-ui`），与 Win11 对话框主按钮同一套语言。
- 传运区间距按新尺寸重排，上一首 / 下一首仍是 40dp 的控制填充按钮，不再和主按钮抢视觉重量。


---

## 26H2-12.27.0（versionCode 113）

### 插件框架：内置插件与自绘页面

插件系统原来只有两类加载器，而且插件能做的事被限制在「往主包界面里追加条目」——侧栏项只能是目录路径，设置页只能是纯文本。AI 助手这种需要一整页对话界面的插件，用老 API 写不出来。

- **第三种加载器 `Builtin`（内置）**：插件逻辑随包分发，`runtime = builtin` + `builtin_class` 指向 `BuiltinRegistry` 里的短键。不使用 `Class.forName` 反射（R8 会改名并裁掉没人直接引用的类），改成显式工厂表，漏挂会在编译期暴露。清单放在 `assets/plugins/*.fep`，每次启动自动装载，不需要解 dex，也不需要风险确认。
- **新能力 `sidebar_page`**：`SidebarItem` 增加 `pageId` 与 `frameless`，插件可实现 `FEPluginPages.page(ctx, pageId)` 返回一段 Composable。只有内置插件能用——外部 dex 插件带进来的 Compose 和主包不是同一份运行时，硬塞会在重组时崩。主包只负责铺满屏幕、把返回键交回自己的路由；页面内部的顶栏、滚动、输入、弹层全归插件。
- 侧栏「插件」分组会区分「目录项」和「页面项」，页面项选中态跟随当前打开的插件页；插件被禁用、卸载或加载失败时，页面自动退场而不是留一层空白。
- **插件改为启动即扫描**：以前要先打开一次插件管理页，侧栏插件入口才出现；现在首帧之后就位。

### AI 助手（内置插件 1.0.0）

侧栏 →「插件」→「AI 助手」，或直接点侧栏的 AI 条目。视觉按移动端对话产品做：中性灰阶、满屏消息、贴底输入胶囊，不套 Mica 与命令栏。

- **对话**：SSE 流式输出，逐字上屏，等待首字时三点打字动画，结尾闪烁光标；流式过程中可随时停止，停止后已生成的部分保留并落盘。
- **多会话**：左侧抽屉列出历史对话（标题取首句、显示条数与相对时间），可新建、切换、删除；会话与消息存本机 JSON，按 40 会话 × 200 条裁剪。
- **设置**：兼容模式（OpenAI / DeepSeek / Kimi / 智谱 / 通义 / 硅基流动 / Ollama 本机 / 自定义）、接口地址、API 密钥（可切换明文）、模型名、温度滑条、系统提示词。
- **自动检测可用模型**：`GET {base}/models` 列出来回填成可点的模型块，同时写进对话页标题处的模型面板，切换不用回设置。
- **附件**：照片走系统照片选择器，解码后缩到长边 1280 存 JPEG 再 base64（原图直塞会几十 MB）；文本类文件与 `.docx` 直接抽文字，最多 6 万字；其它二进制明确拒绝并说明原因，不发乱码给模型。
- 地址归一：只填域名自动补 `/v1`，误填 `/chat/completions` 也认；服务端不支持流式时退回一次性解析 `choices[0].message.content`；401 / 404 / 429 / 5xx 带原始错误体。
- **明文流量**：`usesCleartextTraffic=true`。局域网 SMB / WebDAV 与 `http://127.0.0.1:11434` 的 Ollama 都是明文端点，targetSdk 36 默认禁止，不放开的话本机模型根本连不上。


## 26H2-12.28.0（versionCode 114）

### 撤回：AI 助手不再内置

12.27.0 把助手直接编译进了主包 dex，走的是额外的第三种加载器。这违反插件系统的边界：能用插件做的事不该写进主包，用户也没法单独停用、替换或升级它。本版删掉那条内置链路，助手改为独立插件包 `anti-gravity-code.fep`，走原有的 Yesterday 加载器。

### 插件 API 的最小必要扩展

助手需要「整屏页面」和「自己的图标」，老 API 给不了。只加这三处，其余不动：

- **`FEPluginViewPages`**：插件返回一个 `android.view.View`，主包用 `AndroidView` 铺满整屏，并提供 `PluginPageControl.close()` 让页面自己退场。配套 `SidebarItem.pageId` + `PluginCapabilities.SIDEBAR_PAGE`。
  - **为什么是 View 不是 Composable**：外部 `.fep` 是独立编译的 dex，而主包 release 开了 R8，`androidx.compose.runtime.Composer`、`kotlin.jvm.functions.*` 这些类名全被改过。插件 dex 里对这些名字的调用在真机上直接 `NoClassDefFoundError`——这不是权限问题，是混淆边界问题。View 用的全是系统类，不受影响。
- **`FEPluginContext` 加 `appContext` / `readResource(name)` / `subscribeFileSelected(listener)`**：插件需要 SharedPreferences、ContentResolver；图标要能从自己包里读；Java 插件不该被迫实现 `kotlin.jvm.functions.Function1`（同上混淆原因）。`readResource` 读的就是 `icon.png` 这类包内条目。
- **`SidebarItem.icon`**：侧栏项可以带一张 PNG，主包按原尺寸缩到 15dp 绘制，四角微圆；不给就用通用插件图标。

### 修复：FeVersion 认不出正式版号

`FeVersion.compatible()` 只认 `26H2Beta10.11` 形式。12.1.0 起版本号改成 `26H2-12.27.0`，解析失败 → `compatible` 恒 false → **所有插件一装上就报「需要 FE 更高版本」**，等于插件系统从 12.1.0 起一直是哑的。现在 Beta 与实际版本统一成同一把尺子比较：`Beta N.M → N + M/1000`，`x.y.z → 1000 + x*10 + y + z/1000`。

### 新插件：anti-gravity code 1.0.0

独立 `.fep`，97 KB，不占主包体积。OpenAI 兼容对话助手，界面按移动端对话产品做，不是 Fluent 窗口套壳：

- 流式 SSE 逐字上屏、首字前三点动画、随时停止且保留已生成内容
- 多会话抽屉（标题取首句、条数、相对时间），长按删除，新会话独立
- 设置页：服务商预设（OpenAI / DeepSeek / Kimi / 智谱 / 通义 / Ollama 本机）、地址、密钥、模型、温度、系统提示词；「自动检测可用模型」走 `GET /models` 并把结果变成可点的模型块
- 附件：主包 SAF 选择器选图或选文本，图片自动缩到 768 存 JPEG 再转 base64，文本截到 40 万字以内直接拼进正文
- Markdown 轻渲染：围栏代码块单独成块、等宽、横向滚动，行内 `code` 与 **粗体** 都保留
- 全部图标 Canvas 手绘（插件 dex 无资源表），消息淡入、抽屉滑出、设置滑入都是原生属性动画


## 26H2-12.29.0（versionCode 115）

### 修复：FeVersion 认不出正式版号，插件系统从 12.1.0 起一直是哑的

根因在解析，不在比较：老实现只有一条正则 `^(\d{2})H([12])(?:Beta([\d.]+))?$`，只认 `26H2Beta10.11`。12.1.0 把版本号改成 `26H2-12.27.0` 之后，当前版本解析直接返回 null，`compatible()` 于是恒为 false——任何插件、任何 `min_fe_version`，装上都报「需要 FE 更高版本」。

现在的解析与比较统一成一套：

- 三种写法一起认：`26H2Beta10.11`（可多段）、`26H2-12.27.0`（可少写段）、`26H2`（视为该半年最高）。
- 比较顺序：年份 → 半年 → 等级 → 数字段逐段（缺位补 0）。等级固定 Beta(0) < 正式版(1) < 只写半年(2)，所以同期正式版必然高于任何 Beta。
- 数字段按整数比，`12.10 > 12.9`，不再有字符串比较的坑。
- 段数与段长都有上限（6 段 / 9 位），一长串数字不会被当成版本号。
- 任一边解析失败一律返回 false：版本不清楚时拒绝，绝不放行。
- `currentVersion()` 的兜底值从 `26H2Beta10.11` 改成 `26H2Beta0.0`——原来那个兜底会让所有插件在新机上无条件通过版本检查。

配 `FeVersionTest`（14 组，180 余个断言）：正式版/ Beta / 只写半年、多段与缺段、`12.10` 对 `12.9`、跨半年跨年、大小写与空白、十几条非法输入、以及「12.28.0 必须满足 12.27.0 但拒绝 12.29.0」这类真实清单组合。

### 修复：插件「选文件」会把插件页面顶掉，还会把随手勾选当成附件

`openFileSelector()` 的真实行为是把用户切回文件列表并进多选模式，而 `EVENT_FILE_SELECTED` 是「列表里勾了任何一项」都会发的全局事件。结果是：插件里点加号什么都看不见（页面还盖在最上层），而用户在文件列表里随手点一下，就可能被当成给对话挂了附件。

改成一次性的系统选择：新增 `FEPluginContext.pickFile(listener)`，弹系统 SAF，插件页面原地不动，选完解析成 `FileEntry` 回调一次，取消回调 null。ActivityResult 在 Compose 侧注册，状态层只存启动器。`subscribeFileSelected` 与 `FileSelectedListener` 撤掉——它从一开始就是错的事件语义。

### 其他

- 侧栏页面归属认不出来时给一句提示，不再拿第一个插件顶上去（那会打开别人的页面或一片空白）。
- 插件管理里的能力名翻成中文，不再直出 `sidebar_page` 这种内部标识。
- anti-gravity code 升到 1.0.1，`min_fe_version` 提到 `26H2-12.29.0`（它用到了新的 pickFile）。

## 26H2-12.30.0（versionCode 116）

### 修复：插件对话页点加号没有任何反应

两条原因叠在一起，所以看起来"点了跟没点一样"：

1. 宿主那侧 `openFileSelector()` 的真实语义是「切回文件列表并进多选」，插件页面还盖在最上层，用户看不到任何变化；老插件调的就是它。
2. 新链路 `pickFile` 一旦拿不到 ActivityResult 启动器、或者启动抛异常，回调只是静默给 null，插件什么提示都不给。

现在：

- 加号先弹一个底部操作层——「选择文件或图片」「从剪贴板粘贴文字」。点下去立刻有可见反应，不再赌选择器能不能起来。
- 选择器启动包了 try/catch，失败弹 toast；宿主没挂上启动器时也明确 toast，并把 null 正常回给插件，插件会提示「没有选择文件」。
- 老插件调 `openFileSelector()` 时，宿主顺手把插件页收起来，让「切回文件列表」这件事真的看得见。

### 新：多服务商、多模型

- 设置页改成两层。第一层是服务商清单，可以加很多家，每家一套地址 + 密钥 + 自己的模型池；第二层是单家编辑，带「检测这家的模型」，检测结果变成可点的模型块。
- 对话页标题下面显示「服务商 · 模型」，点一下弹模型面板，跨服务商直接切——OpenAI 写代码、DeepSeek 日常、本地 Ollama 断网用，点着换就行，不用回设置。
- 老的单组地址/密钥/模型自动迁移成一家「默认」，不用重填。
- 预设补了 SiliconFlow，Ollama 那个预设保留给本机模型。

### 新：功能补齐

- 每条回答长按即复制；最后一条回答下面常驻「复制 / 重新生成」，重发不用重打问题。
- 代码块右上角独立「复制」，不用长按选半天。
- 抽屉顶部「导出」，把整段对话按 Markdown 复制走。
- 剪贴板里的文字可以当附件发出去，不用先存成文件。

### 插件运行时选型（为 agent 版定）

详细取舍写进 `docs/plugin-runtime-decision.md`，结论：1.x 继续 Yesterday + Dex（`.fep`，页面用系统 View）；agent 版换 Ftjao（`.nfep`），只多申请 `long_running_stream`，要执行命令再加 `external_command`。理由是 agent 的核心诉求是「页面关掉任务还得跑、流不能断、工具要能落地」——这三条 Yesterday 没有对应能力声明，Ftjao 有；而 `FtjaoPluginContext` 继承 `FEPluginContext`，业务代码可以整块复用，换的只是入口基类和清单。

- anti-gravity code 升到 1.1.0，`min_fe_version = 26H2-12.30.0`。

---

## 26H2-12.31.0（versionCode 117）

这一版是 anti-gravity code 的 Agent 版：模型不再只会「读文件」，能自己列目录、读、写、删、跑命令。

### 新：插件 API 增加 shell 执行

- `PluginApi` 新增能力 `shell_exec` 与 `ShellExecResult(code, out, err)`，`FEPluginContext.execShell(command, timeoutMs)` 对插件开放，`shell_exec` 归入 Yesterday 加载器允许集合，`.fep` 插件不必转 Ftjao 就能跑命令。
- `PluginShell` 用 `/system/bin/sh -c` 执行，工作目录固定为终端那棵树（`files/terminal/home`），PATH 依次带上 `$HOME/bin`、Python 运行时、`/system/bin`、`/system/xbin`、`/product/bin`、`/vendor/bin`；HOME/PWD/TMPDIR/SHELL/LANG 显式注入，继承 ANDROID_ROOT / ANDROID_DATA / ANDROID_STORAGE / EXTERNAL_STORAGE。
- 默认超时 20 秒、上限 5 分钟，到点先 `destroy` 再 `destroyForcibly`；两路输出各截 256 KB，避免日志撑爆内存；起不来 shell 时返回退出码 -1 与中文原因，不抛异常给插件。

### anti-gravity code 1.2.0：对话模式 / Agent 模式

- 顶栏加了模式开关，两枚图标直接切。对话模式保持原样；Agent 模式接管发送按钮，走工具调用循环，最多 8 步（设置里可调 1–20）。
- Agent 的工具集 10 个：列目录、读文件、写文件、建目录、移动、删除、搜索、查属性、跑命令、看环境。每次调用在气泡里留一行「· 工具 目标」，失败的画「×」并带原因；最终结论出来时，完整轨迹收进一张卡片。
- 路径守卫：相对路径和 `~` 按设置里的工作目录展开，规范化后必须落在 `/sdcard`、`/storage`、`/mnt`、插件自己的目录或 `/data/local/tmp` 之下，系统分区一律拒绝；存储根目录禁止删除；设置里关掉「允许改动文件」就只剩只读。
- 读文件上限 220 KB，目录列出 400 项，搜索 200 条、深度 12；二进制只给前 200 字节十六进制，避免把 GB 级镜像读进上下文。

### 新：本地 Linux 运行环境

- 首次切到 Agent 模式会弹引导：说明要备 home / bin / tmp，从系统 toybox 链出 46 条基础命令（ls、cat、cp、mv、rm、grep、find、sed、awk、tar、sha256sum…），写好 `.agrc`，最后跑一次自检；全程离线，1~2 秒。
- 链接失败退回 `#!/system/bin/sh exec /system/bin/toybox <applet> "$@"` 包装脚本，两种都不行才跳过那一条。
- 自检通过才置就绪标记，没通过会在设置里显示原因；装了 Python 运行包会额外提示可以直接跑 `.py`。
- 设置里「Agent」那栏能重跑准备、换工作目录、开关写权限、调步数。

### 新：设置页重做

- 顶部四栏图标 Tab：通用 / 服务商 / Agent / 关于，选中染强调色并带一根短横；改动的输入切栏自动提交，来回切不丢。
- 通用：模式两张卡（当前那张带描边和「当前」标签）、温度滑杆、系统提示词。
- 服务商：清单卡显示地址、当前模型、模型数，可删；编辑页有名称、地址、7 个预设、密钥、当前模型、检测模型、模型块点选。
- Agent：环境状态、重跑准备、Python 提示、工作目录、写权限开关、步数步进器。
- 关于：能力清单与边界（不提权不 root、只放行外置存储、密钥只在本机）。

### 新：斜杠命令

- 输入框打 `/` 弹出命令面板，边打边过滤，最多 6 条：`/new` `/clear` `/model` `/system` `/agent` `/chat` `/env` `/export` `/help`，点一条直接执行，`/help` 打开命令说明。

### 修

- 插件代码里一处文本块写法在 `--release 11` 下编不过，改成普通字符串拼接。
- `ShellExecResult` 的合并输出是 Kotlin 属性，插件侧按 `getAll()` 取，之前写成 `all()` 编译失败。

### anti-gravity code 1.3.0：回到 .nfep，Agent 能看图，接上 MCP

- **加载器换回 Ftjao（`.nfep`）**：按 `docs/plugin-runtime-decision.md` 的定稿执行，agent 版走 Ftjao 而不是 Yesterday。清单加 `ftjao_required = true`，包里还是 `manifest.fep` + `plugin.dex` + `icon.png` 三件，只是扩展名换成 `.nfep`。代价是要在插件管理里打开「允许 Ftjao 高风险插件」并逐次确认，这是 Ftjao 的闸门，不是 bug。同一 `id` 的 `.fep` 必须先删掉，否则会因 ID 重复拒绝加载。
- **Agent 能看图**：图片不再塞成「读不了图」的占位文字，直接按 `image_url` 分片跟着消息进协议，历史里的图也会带；MIME 按魔数认（PNG / GIF / WEBP / BMP / JPEG），不靠扩展名。模型不支持视觉时服务端会报错，提示语会点明「换个支持视觉的模型」。
- **MCP**：新增 HTTP 型 MCP 客户端（Streamable HTTP），`initialize` → `notifications/initialized` → `tools/list`（带 cursor 翻页）→ `tools/call`，响应既收普通 JSON 也收 `text/event-stream`，`Mcp-Session-Id` 会在进程内续用。工具以 `mcp__服务器__工具` 前缀并入模型工具表，和内置的十个工具一起调用，结果里的 text / image / resource 都能折成文字回给模型。
- 设置页第五栏「MCP」：服务器清单（开关、工具数）+ 单台编辑（名称、地址、鉴权头、连接并拉取工具、工具块、启用开关、删除）。斜杠命令补 `/mcp`，直接看接了几台、各带多少工具。
- stdio 型 MCP 不支持：手机上跑不了 node / npx，需要本地工具的 server 请在电脑上起，再用局域网地址接进来。

### anti-gravity code 1.9.8：输入卡片改成自绘排版，界面带布局自检行

- **前提被推翻**。1.9.7 装上后三处标记都显示 1.9.7，说明屏幕上跑的就是新代码，之前「跑的是旧包」的判断是错的；1.9.5 的 `hugHeight`、1.9.6 的显式 44dp 输入框在这个环境里都没有按预期生效（截图上时钟 y=293、提示 y=358、工具行仍在 y=1415，中间空了约 1000px）。
- **换掉测量方式**。输入卡片不再是 `LinearLayout`，改为插件自绘的 `ComposerCard extends ViewGroup`：三块内容（思考时钟 / 输入框 / 工具行）各自单独测量，输入框按 `EXACT` 规格拿 44dp（多行时按行数给到 128dp 上限），卡片高度 = 内边距 + 时钟 + 输入框 + 2dp 间隔 + 工具行，`onLayout` 逐块摆放。`LinearLayout` 的测量流程不参与这张卡片，父层递什么规格都不可能把它撑成整屏。
- **删掉 hugHeight**。卡片高度已经由 `ComposerCard` 定死，旧的「按子视图实测高度反算容器高度」逻辑整体移除，避免两套算法互相打架。
- **界面自检行**。顶栏标题下面加了一行 7.5sp 的灰色读数：`卡/框/工/包` 四个实测高度、卡片与输入框的 `lp`、卡片与输入区的子视图列表（类名:实测高度(lp)）、屏幕与纵向列的子视图高度。万一还是不对，一张截图就能定位是哪一层在膨胀，不用再猜。
- **版本**。插件 1.9.8，关于页 `版本 1.9.8 · build 350`（198 − 100 − 28 = 70，70 ÷ 2 × 10 = 350）。

### anti-gravity code 1.9.7：界面里带上构建标记，装没装上一眼可辨

- **为什么加**。1.9.5 / 1.9.6 装上去后截图与 1.9.4 逐像素一致（卡片上沿 y=266、工具行 y=1413、左边框画到屏幕底），而 1.9.6 已把输入框钉成显式 44dp——若它真在跑，工具行会落在 y≈640。屏幕上的还是旧代码，但只看界面无从判断装的是哪一版。
- **做法**。思考计时行空闲态文案改为 `思考 还没开始 · 1.9.7`，构建号直接画在界面上；侧栏副标题与关于页同步为 1.9.7 / build 345。
- **顺带说明**。宿主按文件名排序扫描 `/storage/emulated/0/Android/media/com.explorer.apk/plugins`，同 id 后注册的覆盖先注册的：目录里若留着旧的 `anti-gravity-code*.nfep`，排序靠后的那份会顶掉新包。换包前先把这个目录里同 id 的旧包删干净。
- **版本**。插件 1.9.7，关于页 `版本 1.9.7 · build 345`（197 − 100 − 28 = 69，69 ÷ 2 × 10 = 345）。

### anti-gravity code 1.9.6：输入框不再参与测量，尺寸全由代码给死

- **上一条为什么没落地**。1.9.5 装上去后界面与 1.9.4 逐像素一致（卡片上沿都在 y=266、左边框都画到屏幕底），说明跑的还是旧代码：宿主 `PluginPageScreen` 用 `remember(pluginId, pageId, ready)` 缓存整页 View，插件换包但页面不重建时，屏幕上还是旧的控件树。换包后要退出这个页面再进（或重启主包）。
- **这一版从根上断掉测量依赖**。输入框不再用 `WRAP_CONTENT`，创建时就是显式 `44dp`；文本变化时按 `getLineCount()` 重算 `1~6 行 × 行高 + 内边距` 并显式赋值，高度永远由代码给定，`EditText` 没有机会把卡片顶起来。
- **自愈兜底**。`hugHeight` 里补一条：卡片内容高度仍然超过 250dp，说明输入框还没被压住，直接把输入框改写回 44dp 重排；下一帧再按子视图实测高度把卡片钉成内容高度。
- **诊断入口**。长按输入框左上角「思考 …」那一行，toast 会打出「列 / 对话区 / 输入区 / 卡片 / 输入框」五个实测高度。
- **版本**。插件 1.9.6，关于页 `版本 1.9.6 · build 340`（196 − 100 − 28 = 68，68 ÷ 2 × 10 = 340）。

### anti-gravity code 1.9.5：输入卡片不再被撑满整屏

- **问题**。1.9.4 装到机器上后，输入卡片按整屏高度铺开：卡片顶到功能栏下面、直接吃满屏幕，中间的对话区被压成 0 高，卡片下方的说明行与统计条被顶出屏幕。页面结构本身没动（顶部栏 / 对话区 / 输入区 / 统计条），是卡片在部分机器上被父层按「可用高度」测量。
- **修法一：卡片钉成内容高度**。新增 `hugHeight(view)`：布局结束后按子视图实测高度加内边距、外边距重算一次「内容需要多高」，卡片实测高度大于这个值就把它钉成内容高度并重新布局，一帧内收敛。输入卡片与它外面的输入区容器都套上，卡片从此只占内容那么大。
- **修法二：输入框封顶**。`EditText` 明确 `setMinHeight(38dp)` / `setMaxHeight(128dp)`，保留 `minLines 1` / `maxLines 6`，并加一层布局兜底：高度超过 128dp 就改写为 128dp 重排。超出六行的内容在框内滚动，不再向上长。
- **结果**。对话区重新拿回剩余空间，统计条回到输入框下方，卡片高度回到内容高度。
- **版本**。插件 1.9.5，关于页 `版本 1.9.5 · build 335`（195 − 100 − 28 = 67，67 ÷ 2 × 10 = 335）。

### anti-gravity code 1.9.4：功能栏改成点开选，不再循环切换

- **为什么会烦**。目录、权限、越界、思考、多模态这五个 chip 原来是「点一下切到下一个值」，三个权限、三档思考得连点才知道自己在哪，越界和多模态更是纯盲切。
- **现在**。点一下从底部弹出选项：当前值那一行带勾、描边高亮，其余每行一句说明，点哪行就是哪行，选完自动收起并给一句 toast。目录仍是文件夹选择器，设定仍是编辑面板，五个 chip 统一带 `▾`，一眼能看出这里能展开。
- **新增**。`sheetPanel(title)` 统一面板开头（拖手 + 标题），`optionRow(title, desc, selected, action)` 统一选项行；`showPermSheet` / `showScopeSheet` / `showThinkSheet` / `showVisionSheet` 各自一套，配 `setPerm` / `setEscape` / `setThink` / `setVision` 落值，落值后统一 persist、换策略、刷新参数条。
- **版本**。插件 1.9.4，关于页 `版本 1.9.4 · build 330`（194 − 100 − 28 = 66，66 ÷ 2 × 10 = 330）。

### anti-gravity code 1.9.3：清掉界面上的 null、输入框左上角加思考计时

- **null 的根子找到了**。Android 自带的 org.json 跟标准实现不一样：字段值是 JSON 的 `null` 时，`optString` 会把 `JSONObject.NULL` 转成字符串 `"null"`（不是空串）。流式回来的分片里 `content` / `reasoning_content` / `tool_calls[].function.name` / `arguments` 但凡有 null，就被当成正文一路打进气泡、思考卡、步骤卡，几片连在一起就是 `nullnull`。桌面测试用的是真正的 org.json（null 会读成空串），所以一直没复现。
- **修法**：新增 `Ag.plain(JSONObject/JSONArray)`，把显式 null 递归换成空串；网络回来的包统一走 `AgApi.parse(...)`，落盘的 `chats` / `providers` / `mcp_servers` / `collapsed_roots` 解析完也过一遍，模型给的工具参数同样。桌面用含 null 的嵌套 JSON 验证过：`content`、嵌套 `delta.content`、`function.name`、`arguments`、数组里的 null 全部读成空串。
- **输入框左上角加了一只表**。输入卡片最上面一行左侧显示：思考进行中 `思考 0:07 · 累计 1:23`（accent 色，250ms 刷新一次）；结束时 `思考 上轮 0:12 · 累计 1:23`；还没思考过显示 `思考 还没开始`。计时只统计模型真正吐思考（reasoning / thought）的时段，正文第一个字到达、出错、手动停止都会停表。
- **累计按对话存**。`AgStore.Chat` 新增 `thinkMs`，换对话、重开页面都会读回这条对话自己的累计值，新对话从 0 起。
- **版本**。插件 1.9.3，关于页 `版本 1.9.3 · build 325`（193 − 100 − 28 = 65，65 ÷ 2 × 10 = 325）。

### anti-gravity code 1.9.2：子智能体面板、用户消息可选中

- **子智能体面板**。AI 一旦开了子智能体，输入框下面那条（跟「上下文 / token」同一级）就会长出一个按钮「子智能体 N 个 · 跑着 M ›」。点开是这一轮所有子智能体的清单：名字、用的模型、目标一句、状态（跑着 / 完成 / 失败）；再点一个进它自己的对话——目标、完整过程（每次模型输出、每次工具调用与结果，等宽字体、可选中复制）、结论（按 Markdown 渲染），左上角「‹ 返回」回到清单。
- **轨迹怎么来**。`AgGroup.Sink` 新增 `agentStart` / `agentStep` / `agentDone` 三个回调，`loop` 里在开工、每次工具调用、每段输出、收尾各埋一次；`AgTools` 用一个 `AgentWatch` 接口转给界面，界面按名字归到对应的子智能体上，全程在主线程更新。任务组与单个 spawn 走同一条路，所以两边都能看。
- **用户消息能选中了**。用户气泡的正文以前没开 `setTextIsSelectable`，长按只会滚动、选不了字；现在可以长按选词、拖动手柄、复制。工具轨迹卡也一并开成可选。
- **版本**。插件 1.9.2，关于页 `版本 1.9.2 · build 320`（192 − 100 − 28 = 64，64 ÷ 2 × 10 = 320）。

### anti-gravity code 1.9.1：统计条挪到输入框下方、技能系统

- **上下文与 token 挪到输入框下面**。1.9.0 把它塞在输入卡片里、跟附件/模型/朗读挤一行，谁看都是「在框里」。现在输入卡片只留附件、模型、朗读、发送，卡片外单独一条：左边「已用 / 窗口 · 占用 % · 累计 tok」，超 85% 变红，点整条打开明细面板。输入区不再被这一行撑高。
- **技能系统（正式支持更多技能）**。新增 `AgSkills`：内置 5 套可调用的操作手册——Android 工程、Office 文档、任务组、Linux 环境、MCP 服务；系统提示只列名字与一句说明，模型需要时用 `use_skill` 取全文，避免每轮把几千字塞进上下文。
- **自定义技能不改代码**。在工作目录下的 `.ag/skills/` 放 `.md` 即生效：首行 `# 名字`、下一段一句说明、剩下是正文；也认 `---` 包起来的 `name:` / `desc:` 头。文件多于 12 000 字会截断，单文件上限 400 KB。同名时内置优先。
- **工具与入口**。工具表新增 `list_skills` / `use_skill`；斜杠命令新增 `/skills`，弹出技能面板，点一条就把「用「某技能」：」写进输入框；设置「关于」里写明内置套数、自定义目录的绝对路径与文件格式。
- **版本**。插件 1.9.1，关于页 `版本 1.9.1 · build 315`（191 − 100 − 28 = 63，63 ÷ 2 × 10 = 315）。

### anti-gravity code 1.9.0：实时思考、可展开步骤、上下文计量、谷歌工具环

- **一轮最多 20 个子智能体，且不叠加**。`AgTools` 新增 `MAX_AGENTS = 20` 与本轮计数：每个 `spawn_agent` 占 1 个名额，`task_group` 一次性占整组成员数，名额不够就整组不开；超额时工具直接返回「这一轮已经开了 20 个子智能体，到上限了」，模型只能自己接着干。计数在每次任务开始时清零，跨轮不会累加。一层限制（子智能体不能再开子智能体）保持原样。
- **设置页顶栏真正居中**。顶栏从线性布局换成 `FrameLayout`：标题按整屏宽居中、左右各留 44dp，返回键与「保存」按 40dp 钉死在两端。之前标题虽然带 weight 居中，但右侧「保存」两字撑不满 40dp，视觉上就是文字偏左、图标偏右；现在不受两侧宽度影响。
- **思考实时可见**。Agent 改走流式：服务端的 `reasoning_content`（OpenAI 兼容）与 `thought` 分片（Gemini）边收边显示在「思考中…」卡片里，正文第一个字到达时卡片自动收起并标出思考 token 数，点标题行随时展开；思考文本可选中复制。
- **每一步都能展开**。工具调用不再只有一行灰字：标题行保留「· 工具名 目标」，点开是两块代码卡——「输入」是这次调用的完整参数（`run_shell` 就是那条命令，`write_file` 就是写入的正文）与「结果」，各截断到 1600 字，等宽字体、可长按复制。
- **上下文占用与 token**。输入框最底部一行常显「已用 / 窗口 · 占用百分比 · 累计 token」，占用超过 85% 变红；点一下弹出面板：环形之外的占用条、系统提示 / 自定义指令 / 历史条数 / 图片各自的估算、本对话累计输入输出、本轮每一次请求的输入输出明细。窗口大小按模型名估（Gemini 1M、Claude 200K、GPT-4.1/5 400K、DeepSeek 64K、Qwen/Kimi 128K 等），面板里注明是估算。累计值随对话存盘，重进不丢。
- **谷歌兼容模式补齐工具环**。`AgApi` 新增 `agentTurn`：OpenAI 兼容与 Gemini 原生共用一套流式工具环，Gemini 侧把 `messages` 翻成 `contents`（`tool_calls` → `functionCall`、工具回执 → `functionResponse`），工具声明翻成 `function_declarations` 并剥掉 `$schema` / `additionalProperties` / `strict` 这些 Gemini 不收的字段，`toolConfig` 设成 AUTO。Agent 模式不再拦谷歌服务商，图片消息在谷歌侧也按 `inline_data` 正确带上。
- **FE Agent Android 补完**。模板从 12 个文件扩到 20 个：Gradle 8 + AGP 8.5、纯 Java、不用 AndroidX，带浅色 / 深色两套配色（`values-night`）、自适应图标（`mipmap-anydpi-v26` + 矢量前景）、`build.sh` 裸工具链脚本（aapt2 → javac → d8 → zipalign → 自动生成 debug.keystore → apksigner 签名）、GitHub Actions 工作流、README 与 `.gitignore`。桌面用 Android SDK 37 实构通过：blank 与 settings 两种模板都产出 17 142 字节、V3 签名校验通过、`minSdkVersion 26` 的 APK。
- **版本号**。插件版本 1.9.0；设置「关于」里并排一行 `版本 1.9.0 · build 310`（隐藏号按老规矩算：190 − 100 − 28 = 62，62 ÷ 2 × 10 = 310）。

### anti-gravity code 1.8.0：任务组、选择框、可折叠侧栏

- **任务组**。Agent 模式多了两个工具：`spawn_agent` 开一名子智能体，`task_group` 一次拉一组（上限 5 名）。子智能体跑的是独立的完整小环——自己建消息、自己调工具、自己收结果，改的是真文件、走的是当前对话的权限策略，跟主 Agent 同一套限制。谁干活、拆几块、用哪个模型，模型自己决定，用户不用点。
- **换模型帮忙**。子智能体可以指定设置里已保存的另一家服务商或另一个模型，写法 `服务商名/模型名`、`服务商名`、`模型名` 三种都认，省略则用本对话的模型。系统提示会把可用的服务商与模型列给主 Agent，它才知道能拉谁。Gemini 原生协议的那家没有文件工具，只能做分析、写方案、出代码片段——这一点在给它的提示里写明了。
- **只允许一层**。子智能体拿到的工具表里没有 `spawn_agent` / `task_group`，调用层也再挡一次，避免递归把步数和账单撑爆。
- **选择框**。新增 `ask_user`：提示词含混、方向有好几种、参数要用户拍板时，Agent 会弹一个选项卡片（单选或多选，带说明），用户选完才真正动手；取消的话它会按最合理的默认值继续，并在回答里说明假设。能自己查清的东西不该问，这条写进了系统提示。选择框挂起时会随主题切换 / 退出页面自动释放，不会让工具线程干等。
- **侧栏可折叠**。按工作目录分的项目分组，点标题就收起 / 展开，只留名字和对话数，折叠状态写进本地存储，下次进来还是收着的。
- **侧栏顶部品牌区**。最上面放了插件自己的图标（144×144 透明底 PNG 压进 dex，运行时解一次缓存）和名字 `anti-gravity code`，下面一行 `FE Agent · 1.8.0`。之前顶部一进来就是「新对话」按钮，没有身份。
- **桌面实跑验证**。把任务组的依赖抽成 `AgGroup.Sink`，用假宿主 + 本地假 OpenAI 服务端把整条链路跑通：子智能体确实调用 `write_file`、工具回执真的回填进下一轮、`服务商/模型`、`服务商`、`模型名` 三种写法分别解析正确、任务组两名成员各自成稿并汇总。产物随源码包里带 `AgGroup` 的测试脚手架说明。

### anti-gravity code 1.7.0：齿轮图标、深浅色跟随、谷歌兼容、FE Agent Android

- **设置图标重画**。原来那个是「小圆 + 8 条辐条」，缩到 19dp 就是个太阳。改成 8 个梯形齿 + 厚环，中间留轴孔，齿高 1.5 个单位，缩到 14dp 仍然认得出是齿轮。
- **深浅色跟随系统**。以前 `Ag.init` 只在页面创建时读一次 `uiMode`，系统切主题后界面还是旧配色。现在页面注册 `ComponentCallbacks`，`onConfigurationChanged` 里比对 `UI_MODE_NIGHT_MASK`，真的变了才整页重建：关浮层、停流式、清空视图、重建顶栏/消息/输入区，同时把设置页与安装浮层的引用一并丢掉，不会出现半新半旧的配色。离开页面时注销回调。
- **设置页顶栏对齐**。返回箭头从 40dp 热区里 19dp 图标改成 36dp 热区里 18dp、描边 2.0，箭头视觉中心与热区中心重合；标题与「保存」都关掉字体额外留白（`includeFontPadding=false`）并垂直居中，标题左内边距收到 2dp，右侧保存收到 4dp。主页面顶栏的标题与面包屑同样关掉额外留白。
- **谷歌兼容模式**。服务商多了一个 `kind` 字段：OpenAI 兼容 / 谷歌 Gemini。选谷歌后请求改走 `POST /v1beta/models/{model}:streamGenerateContent?alt=sse` 与 `:generateContent`，请求体按 `contents/parts/systemInstruction/generationConfig` 拼，图片走 `inline_data`（按魔数认 MIME），流式按 `data:` 行解析 `candidates[0].content.parts[].text`，用量读 `usageMetadata`，模型列表读 `/v1beta/models` 并过滤 embedding。地址只填 `https://generativelanguage.googleapis.com` 即可，`/v1`、`/v1beta`、带不带斜杠都能归一到一处。设置页加了协议切换胶囊与预设。Agent 工具环在谷歌模式下暂不可用，切过去会明说并退回对话模式。
- **FE Agent Android**。新增 `android_project` 工具：给包名和目录，直接落一套可编译的 Android 工程——Gradle 8 + AGP 8.5、Java、`namespace`、compileSdk 35、minSdk 可调、Manifest、Activity、布局、主题（DayNight）、README、.gitignore，共 12 个文件；`theme=settings` 出带 ListView 的列表页，默认是能点的单页。模板刻意不用 AndroidX，靠 `android.app.Activity`，少一个依赖就少一处离线构建的坑。这套骨架在桌面用 `aapt2 compile/link → javac → d8 → apksigner` 真跑通过：单页模板产出 12.7 KB 可安装 APK 且签名校验通过，列表页模板 dex 也生成成功。手机里没有 aapt2/d8，工具不会假装能当场出 APK，README 与实际返回都写明去电脑或带 SDK 的环境构建。斜杠命令补 `/android`，系统提示补了对应规则。

### anti-gravity code 1.6.1：Antigravity 式界面、对话级配置、语音朗读

- **界面按 Antigravity 2.0 的骨架重做**。顶栏变成图标组 + 面包屑：左侧栏开关、上一个/下一个对话、搜索；中间两行是对话标题与「项目 · 服务商 · 模型」；右侧搜索、新对话、设置。侧栏改成新对话主按钮 + 自动化/自定义/语音朗读三个入口 + 按工作目录聚合的「项目」分区（目录下挂它的对话，带条数与时间）+ 「独立对话」分区（没绑目录的）+ 底部设置。空态从问句换成 Logo 加大号「欢迎回来」，下面挂三个可直接填进输入框的任务样例。
- **输入区改成 Antigravity 的 composer**：上方一排参数胶囊（项目/权限/越界/思考/多模态/设定），下面一张圆角卡片，卡片内正文 + 底行「+ / 模式 / 模型 / 朗读 / 字数 / 发送」。模式从顶栏挪到这张卡片里，点一下在对话与 Agent 之间切。
- **每个对话真的独立**：模型、专属设定（自定义指令）、自动朗读，加上 1.6.0 的工作目录、权限、越界、思考强度、多模态，一共八项都挂在对话上；切对话即时生效，新对话沿用全局默认。模型选择器改写当前对话，全局只在换服务商时动。
- **语音朗读，两条路**：本机走系统 `TextToSpeech`，云端走服务商兼容的 `POST /audio/speech`（音色 alloy/echo/fable/onyx/nova/shimmer 可选）。本机语音按 `Voice.isNetworkConnectionRequired()` 标出「在线 / 离线」，缺中文离线包时面板直接给「下载离线包」按钮，依次尝试引擎安装页 → 系统文字转语音设置 → 通用设置。朗读前把 Markdown、代码块、图片链接、附件尾巴清掉，按句切分（单句 160 字）逐句入队，长回复不会被引擎截断；语速 0.5x–2.0x。
- **朗读入口**：每条回答下面加「朗读」，输入区「朗读 开/关」控制这个对话是否自动读（开的时候顺手把最后一条也读出来），侧栏与长按都能进语音面板。
- **搜索与导航**：顶栏放大镜按标题与正文搜对话；前进后退按访问顺序走，最多记 30 个。Ctrl+F+D 唤出键盘保留。

### anti-gravity code 1.6.0：FE Agent Office、每对话策略、思考强度

- **FE Agent Office**：新增 `AgOffice`，纯 Java 直接写 OOXML，不引第三方库、不借外部进程，`office_create` 一个工具同时管三种产物——`docx` 有标题/副标题、正文、项目符号、引用块、表格、分页，带 `styles.xml`（中文走微软雅黑）；`xlsx` 多工作表、列宽、数字自动识别、灰底表头；`pptx` 16:9、封面页 + 要点页、自绘主题配色。生成完直接给绝对路径与体积。桌面侧已用 LibreOffice 转 PDF 全部通过，python-docx / python-pptx / openpyxl 均能正确读回。
- **每对话独立工作目录**：`Chat.root` 为空表示跟随全局，选中后只对当前对话生效，切换对话时参数条即时刷新；长按目录胶囊可一键恢复“跟随全局”。
- **每对话独立权限**：只读 / 需确认 / 全部权限三档，默认需确认（写文件前弹授权，120 秒超时即拒）。只读档下写操作直接回绝并说明原因，不被静默吞掉。
- **越界开关**：默认关闭，只允许在工作目录与插件私有目录内活动；打开后可读写存储上的其他位置，但 `/system /vendor /data /proc /sys /dev` 始终在拒绝名单里，开关不会覆盖它。
- **思考强度**：关 / 标准 / 深入三档，写进系统提示词改变行为；仅在服务端确实支持 `reasoning_effort` 的模型（gpt-5 系、o1/o3/o4）上额外带参数，其余模型不发送该字段，避免兼容端点 400。
- **多模态 / 纯文本**：纯文本模式下不发送新图，历史消息里的图也一并剥离，避免把只支持文本的端点顶满。
- **Ctrl+F+D 唤出键盘**：页面级 `dispatchKeyEvent` 捕获，先按 F 再按 D（1.5 秒内），焦点回到输入框并弹出软键盘，同时收起设置层、命令层等覆盖层。
- **输入区参数条**：输入框上方一排可点胶囊——目录、权限、越界、思考、多模态，点一下切一档并给出中文说明，长按目录可复位。

### anti-gravity code 1.5.9

- **换用 Android 原生构建的 proot 作为第一引擎**。1.5.8 的诊断已经把范围收窄：镜像架构对上了（加载器 `ld-linux-aarch64.so.1`，machine 0xB7，设备同样 0xB7），`loader 直跑 usr/bin/dash` 输出 `LOADER_OK`，说明 rootfs 与二进制本身没问题；出问题的只剩 proot 自己——proot-me 的通用静态包在这种内核上开始执行 tracee 后**静默退出 255，一个字都不打**。内置 Termux 的 proot 5.1.107（bionic 链接、专门为 Android 编译，带独立 `libexec/proot/loader`、`libtalloc.so.2`、`libandroid-shmem.so`），随插件一起落地到 `files/linux/termux/`，以 `LD_LIBRARY_PATH` + `PROOT_LOADER` 指过去运行。四个文件以 gzip + Base64 存在 `AgBins` 里，安装时解出，校验过与原始文件 sha256 一致。
- **双引擎自检**：`engines()` 先试内置 proot，再试下载的通用包，每种引擎走一遍参数组合，第一个跑通的就记住（`linux_engine` + `linux_mode`）；通用包下载失败也不再中断安装，只要内置引擎到位就继续。
- **新增两种入口组合**：`dash 直接入口`（不走 `/bin/sh`、绕开 usrmerge 的 `/bin -> usr/bin` 软链目录，直接 `/usr/bin/dash`）、`加载器带起 dash`（由 rootfs 自己的 `ld-linux-aarch64.so.1` 拉起 dash）。参数组合从 6 组扩到 7 组 × 2 引擎。
- **挂载点修正**：`/sdcard` 在 Android 上是软链，绑定它容易把 proot 的挂载解析带偏，改成绑定 `/storage/emulated/0`，且只在它存在时才绑。
- **诊断升级**：参数矩阵按引擎分组打印，全挂时自动跑一次 `proot -v 9` 并把 stderr 末尾 8 行写进报告与 `linux/diag-*.txt`；每次执行前清掉 `run.out` / `run.err`，不会再读到上一轮的残留。
- 安装页来源说明补上 proot 5.1.107（Termux 构建，GPL-2.0，源码 `termux/proot`）。

### anti-gravity code 1.5.8

- **修复按钮文案与实际下载的发行版不一致**。安装页的启动按钮在做 1.5.7 删 Alpine 时漏改：选中 Ubuntu 20.04 依然显示「下载并安装 Alpine（约 4 MB）」，点下去实际下的是 26 MB 的 Ubuntu 20.04；选 24.04 时大小又写成 26 MB。文案改为由 profile 直接推导（名字 + 对应体积），不再有第二处手写。
- **profile 归一化**：`normalizeProfile()` 只认 `ubuntu2004` / `ubuntu`，旧版本存下的 `alpine` 一律折回 Ubuntu 20.04；`install()` 入口、`profile()` 读取、安装页重绘三处都过一遍，界面上显示的发行版与 `rootfsUrl()` 解析出的地址不会再分叉。
- `profileName()`、`rootfsUrl()`、`expectedSize()` 的兜底分支全部指向 Ubuntu 20.04，未知取值不可能再拼出别的发行版地址。
- **下载步骤带发行版名字**：进度行显示「下载系统镜像 Ubuntu 20.04 base」，下方地址栏显示完整 URL，可肉眼核对。
- **Android 9 上隐藏 Ubuntu 24.04 选项**：24.04 的 glibc 2.39 会用 `rseq` / `faccessat2`，SDK < 29 的白名单里没有，装机也起不来，安装页与设置页在低版本系统上只保留 20.04，避免再选到走不通的那条。
- 版本说明文案改为「Ubuntu 官方 base rootfs（20.04.5 / 24.04.3）」，去掉 Alpine 字样。

### anti-gravity code 1.5.7

- **根因修复：镜像架构映射错误**。`arch()` 返回 `aarch64` / `arm` / `x86_64` / `x86`，而根文件系统的架构映射写成了 `"arm64".equals(arch)`，在 aarch64 设备上永远不成立，于是每次都给设备下 **amd64** 镜像。这正是「加载器是 `usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2`」「执行报 not executable」「proot 退出码 255 且无任何输出」的直接原因——此前 1.5.6 及更早版本的 Ubuntu 安装，全部是错架构镜像。映射改为 aarch64→arm64、arm→armhf、x86_64→amd64、其余 i386。
- **安装时校验镜像架构**：新增 `findLoader()` 与 `elfMachine()`，解包完成后读加载器的 ELF 头 `e_machine`（0xB7=AArch64、0x28=ARM、0x3E=x86_64、0x03=i386），与设备要求不符立即报「镜像架构不匹配」并打印双方取值，不再往下白跑六种参数组合。
- **诊断报告新增一条事实**：「镜像加载器 <文件名>，ELF machine 0x..（设备需要 0x..）」。
- **移除 Alpine 选项**：1.5.5 起已证实 Alpine 3.20 的 musl 二进制在 Android 9 上于入口被 `Bad system call`（SIGSYS）杀，架构正确也不通，UI 里不再提供该卡片，只保留 Ubuntu 20.04（默认）与 Ubuntu 24.04。
- 验证：`ubuntu-base-20.04.5-base-arm64.tar.gz` 解包后加载器为 `usr/lib/aarch64-linux-gnu/ld-2.31.so`，ELF machine 0xB7，`bin/sh -> dash`；glibc 2.31 的加载器与 dash 启动阶段只用 `openat` / `newfstatat` / `access` / `mmap` / `brk` / `rt_sigprocmask` 等旧系统调用，不碰 Android 9 白名单里没有的 `statx` / `rseq` / `faccessat2` / `clone3`。

### anti-gravity code 1.5.6

- **确认根因：目标 rootfs 的二进制在入口处被应用沙箱杀掉。** 本地用一份静态程序（`raise(SIGSYS)`）充当 `/bin/sh` 复现：proot 以 **退出码 255、两路输出为空** 结束——与设备上四次失败的表现完全一致。也就是说 proot 本体没有问题，是它拉起的孩子被信号终止了。
- **锁定被拦的系统调用。** 静态解析 Alpine 3.20（aarch64）的 `ld-musl-aarch64.so.1`，其中引用了 `statx`(291)、`faccessat2`(439)、`fchmodat2`(452)、`membarrier`(283)；Android 9 的应用 seccomp 白名单（`arm64_app_policy`）不含这些调用，一旦执行即 SIGSYS。Ubuntu 24.04 的 glibc 2.39 还会用 `rseq`(293)，同样不在白名单。
- **改用 Ubuntu 20.04 base（glibc 2.31）作为默认发行版。** 它早于 rseq / faccessat2 / statx 的引入，是 API 28 上可用的选择；Ubuntu 24.04 与 Alpine 3.20 保留，标注「需 Android 10 及以上」。默认值同步迁移。
- **修复加载器探测的路径假设**：Ubuntu 走 usrmerge，加载器在 `usr/lib/<tuple>/ld-linux-*.so.*`，此前只找 `lib/ld-*` 导致误报 `NO_LOADER`。现在按 usrmerge 与 musl 两套路径依次查找，并分别打印「加载器自身」与「运行 dash/busybox」两步结果。
- 安装按钮文案按发行版显示下载体积。
- 桌面复验（x86_64）：Ubuntu 20.04 base 探测输出 `LOADER_OK`，`proot` 内 `echo U20_OK`、`/etc/os-release` 正常；Ubuntu 24.04 与 Alpine 3.20 的探测同样通过（仅用于确认探测逻辑本身正确）。

### anti-gravity code 1.5.5

- **定位到失败点在 rootfs 二进制，不在 proot**：诊断显示 `bin/sh`、`bin/busybox`、`ld-musl-aarch64.so.1` 均在位（软链 0 是统计口径写错，已修正为按 `S_IFMT` 取位），但用 rootfs 自带 musl 加载器直接跑 busybox 会被信号终止，shell 报 `Bad system call`——即应用沙箱的 seccomp 策略拒绝了 musl 二进制的某个系统调用，与 proot 无关。proot 拉起 `/bin/sh` 后 tracee 立刻被信号杀死，proot 于是返回 -1（退出码 255）且不打印任何内容，这正是之前「255 无输出」的来源。
- **新增二进制预检**：解包完成后先绕过 proot，用 rootfs 自带加载器直接运行 busybox（Ubuntu 用 `ld-linux` + `dash`）。不通过就直接给出结论并提示换发行版，不再白跑六种 proot 参数组合。
- **Ubuntu 24.04 base 改为默认发行版并置顶**：glibc 二进制在这类机型上不会被拦；Alpine 保留为可选项，标注「musl · 个别机型会被系统拦截」。
- **修正 rootfs 条目统计**：软链判定改用 `st_mode & S_IFMT == S_IFLNK`，此前恒为 0。
- 桌面复验（x86_64 proot v5.3.0 静态）：`loader 直跑` 对 Alpine 输出 `LOADER_OK`；`proot + ubuntu-base-24.04.3` 全链路输出 `UB_OK`、`Ubuntu 24.04.3 LTS`、`x86_64`。

### anti-gravity code 1.5.4

- **修正 `/bin/sh` 的存在性判断**：rootfs 里的 `bin/sh` 是指向 `/bin/busybox` 的绝对软链，`File.exists()` 会按宿主根目录解析，恒为 `false`。这导致两处误判：自检面板永远显示「bin/sh 存在 false」，且 `installed()` 永远为假——即便 proot 已经跑通，Agent 命令仍会退回宿主 shell。现在改用 `Os.lstat` 判断（不跟随软链），并以 `bin/busybox`、`bin/dash` 作为补充依据。
- **自检改为参数矩阵**：proot 能否启动取决于内核与 SELinux 策略，单一参数组合不可靠。现在依次尝试「标准参数 / 不带扩展参数 / 精简挂载 / 不模拟 root / busybox 入口 / 保守组合」六种组合，第一个输出标记的组合被记入 `linux_mode`，后续所有命令沿用。
- **输出改为落文件读取**：pipe 在个别设备上拿不到 proot 的诊断文本，只剩退出码。现在把 proot 的 stdout/stderr 重定向到 `linux/run.out`、`linux/run.err` 再读回，退出码与文本都能拿到。
- **安装后补齐最小结构**：解包完成即检查 `root`、`tmp`、`dev`、`proc`、`sys`、`etc`、`bin`、`root/agcode`、`root/sdcard`、`root/storage`；`bin/sh` 缺失时按 `busybox`（Ubuntu 为 `dash`）重建软链，建链失败则退化为复制并补执行位。
- **新增「运行详细诊断」**：一键跑完整探测——条目计数、`ls -l` 实测、绕过 proot 用 rootfs 自带 musl 加载器直跑 busybox、六种参数组合逐一执行，报告写入 `linux/diag-<时间戳>.txt` 并显示在安装页，可复制。
- 对照验证（x86_64 静态 proot v5.3.0 + Alpine 3.20.3）：rootfs 完整时 `/bin/sh` 正常进入；删掉 `bin/sh` 后 proot 输出 `'/bin/sh' not found` 并以 1 退出。设备上表现为「255 且两路输出为空」，与缺失 sh 的特征不一致，故自检改为按参数矩阵定位。

### anti-gravity code 1.5.3

- **按进程位宽选 proot**：原实现直接取 `SUPPORTED_ABIS` 的首个 arm64，若宿主进程是 32 位（无 arm64 native 库时常见），执行 64 位 proot 会直接失败。现在先判 `Process.is64Bit()`，32 位进程只取 `arm`。
- **自检增加兼容参数回退**：常规参数（`--link2symlink --kill-on-exit`）失败时自动再用去掉这两项的参数跑一次，成功则记住该模式（`linux_compat`），后续所有命令沿用。
- **自检失败输出可诊断信息**：给出两套参数的退出码、stdout、stderr，附架构、进程位宽、SDK、proot 体积与可执行状态、`rootfs/bin/sh` 状态、`proot --version` 实测结果；安装页提供「复制诊断信息」按钮。
- shell 环境变量改用 `export NAME=value` 形式，避免个别 shell 对 `NAME=value export NAME` 的处理差异。

### anti-gravity code 1.5.2

- **修复「无法创建 rootfs 目录」**：原实现把 `File.mkdirs()` 的 `false` 一律当失败，而它在目录已存在时同样返回 `false`——一次中断过的安装会留下半成品 `rootfs`，此后每次重试都必然报错。现在按目录真实状态判断（已存在即复用，逐级创建并在失败时给出父目录可写性与可用空间），并新增并发保护：同一时刻只允许一个安装任务。
- **安装改为先解包到 `rootfs.staging`，整份就绪后再整体替换**：替换用重命名完成，不依赖递归删除成功；残留的 `rootfs.old.*` 在下次安装开始前清理。
- **自检不再回退到系统 shell**：原先 `linuxReady` 置位前调用 `exec()` 会走 `plugin.execShell` 分支，自检可能被宿主 shell 的 `echo` 蒙混通过。新增 `execInRootfs()`，自检无条件在 rootfs 内执行。
- **补执行位兜底**：解包后统一为 `bin`、`sbin`、`usr/bin`、`usr/sbin` 与 `lib/ld-*` 补可执行权限。加载器缺少 x 位会导致 proot 报 `loader was not found or doesn't work`。
- 桌面 JVM 复验：真实 Alpine 3.20.3 rootfs 走完「解包 → 暂存替换 → proot 启动」全流程，`/bin/sh` 正常进入，`/etc/alpine-release` 输出 `3.20.3`，`id -u` 为 0。

### anti-gravity code 1.5.1

- **Linux 环境安装页重做**：改为四步安装流程（下载 proot、下载发行版文件系统、解包并写入配置、rootfs 内自检），每步标注「等待 / 进行中 / 完成」；增加百分比读数与阶段明细，发行版选择卡片补充包管理方式与适用场景。文案统一为发布口径。
- **错误提示规范化**：`rootfs`、`proot` 写入失败等提示改为可执行的描述（含目标路径与原因方向），不再出现口语化表达。
- **高危命令授权**（1.5.0 引入，本版沿用）：判定模块 `AgRisk` 覆盖递归删除分区或存储顶层目录、`mkfs`/`fdisk`/`parted`、`dd of=/dev/*`、`mount -o remount`、`pm uninstall`/`pm clear`、`curl|sh`、`reboot`、`setprop` 等模式；命中后弹出确认面板，显示原因与完整命令，拒绝结果回传模型。
- **工作目录选择**：设置 → 工作目录 → 选择文件夹，使用插件内置目录浏览器；支持内部存储与插件私有目录两个入口，选择后相对路径、`~` 与 rootfs 内起始目录同步更新。
- **插件私有目录**：应用私有区 `files/agcode/{workspace,downloads,tmp,logs}`，与用户可见存储隔离，卸载插件时一并删除。

### anti-gravity code 1.4.1

- 安装时合并系统根证书（`/system/etc/security/cacerts`）至 rootfs 的 CA 包，解决设备启用代理或自定义证书后 `apk`、`curl` 在 rootfs 内 TLS 校验失败的问题。

### anti-gravity code 1.4.0

- Linux 运行环境改为真实安装：下载 proot v5.3.0 静态二进制与发行版官方 rootfs，自研 tar.gz 解包（支持 pax 长路径、GNU 长名、软/硬链接、权限位与路径越界校验），安装后于 rootfs 内执行自检，通过方可进入 Agent 模式。
- 命令统一在 rootfs 内执行：`proot --link2symlink --kill-on-exit -0 -r <rootfs>`，绑定 `/dev`、`/proc`、`/sys`，共享存储在 `/root/sdcard`。
- 界面配色与输入区重做；输入区底部显示轮数、上下文估算与累计 token（优先取服务端 `usage`，缺失时按字符估算）。

---

## 26H2-12.32.0（versionCode 118）

- **插件页跨配置变化保持**：新增 `PluginPageSession`，把「当前打开的插件页」放入进程级会话；横竖屏切换等配置变化触发重建后自动接回原页面，不再退回文件列表。插件页在插件尚未加载完成时显示恢复占位，而非误报「打不开」。
- **`MainActivity` 配置变化补全**：`configChanges` 增加 `fontScale`、`locale`、`layoutDirection`、`keyboard`、`navigation`、`touchscreen`，减少不必要的 Activity 重建。
- **Ftjao 插件永久授权**：授权按插件 ID 持久化（`trust_<id>`），确认后重启应用不再询问；撤销入口位于插件管理列表，授权与撤销均有 30 秒冷静期（`trust_cooldown`），冷却期内按钮显示剩余秒数。

---

## 26H2-12.33.0（versionCode 119）

- **插件版本号纳入强制校验**：新增 `PluginVersion`（`parse` / `valid` / `compare`），manifest 的 `version` 必须是点分数字（允许 `v` 前缀、1–5 段、每段 1–4 位），否则加载期直接抛 `ManifestException`，不再允许插件不写版本或写字符串版本混进系统。
- **同 ID 插件按版本替换（核心）**：`PluginHost.register` 与 `PluginLoaders` 的重复 ID 判定由“直接报错丢弃”改为版本裁决——来包版本高于已装版本即视为升级，卸载旧包、删除旧文件后接管注册；低于或等于已装版本则记录日志并删除来包，不再产生“两个包互相顶、谁先扫到谁生效”的僵局。
- **导入路径同样版本感知**：`ExplorerState.importPlugin` 改为先读包内 manifest 与已装版本比对，高版本自动复制为规范文件名 `<id>.fep` / `<id>.nfep` 并触发重扫，提示「已更新到 X」；低版本或同版本提示「已安装 X，这份是 Y，未覆盖」。装插件不再需要先手动删除旧包。旧包文件在被替换前先改名成 `.stale` 让位（避免原地覆盖写坏 ClassLoader 已映射的 dex），扫描完成后再清理。
- **插件页容器随版本重建**：`PluginPageScreen` 的 View 缓存键加入插件 `version` 与 `fileName`，换包后页面强制重建成新包画的控件树，避免旧 View 残留在屏幕上。


---

## 26H2-12.34.0（versionCode 120）

- **插件页桌面快捷方式（新）**：`Shortcuts.pinPluginPage` 用 `ShortcutManagerCompat.requestPinShortcut` 生成指向 `explorer://plugin?plugin=<id>&page=<pageId>` 的图钉；`MainActivity` 三处（`onCreate` / `onNewIntent` / `onResume`）解析 extra 与 data 两种写法，等插件扫描完成再打开页面（早于扫描会把快捷方式误判成“插件没加载”）。页面 id 变更时回落到该插件认领的第一个页面。桌面不支持新 API 时自动退回 `INSTALL_SHORTCUT` 广播，仍然失败才提示“这个桌面不支持固定快捷方式”。
- **插件可用接口新增 `pinPageShortcut(pageId, label)`**：`FEPluginContext` 增加桌面固定能力，返回值 `PluginShortcut.OK / UNSUPPORTED / NO_PAGE`；`PluginHost.pinPageShortcut` 统一从插件包内 `icon.png` 取图标，`PluginContextImpl` 只允许钉自己登记过的页面。
- **插件管理页新增「放到桌面」**：已启用且有页面的插件行上直接出现按钮，一个插件有多个页面时先弹页面选择；提示语与实际结果一致，不把“广播发出去了”说成“已添加”。

### anti-gravity code 1.9.9：去掉布局自检行，收紧提示文案

- **删除顶栏自检行**：1.9.8 为定位输入卡片撑满整屏临时加的那行 `卡/框/工/包` 读数（连同 `refreshDiag`、`diagView` 字段）全部移除。修复已经验证生效——实测卡片高度 282px（约 120dp），输入框 113px，工具行 87px，表情正常。
- **输入提示缩短**：Agent 模式的 `例如：把 Download 里的图片按日期分好文件夹` 换成 `描述任务，我来动手`，对话模式换成 `说点什么`，不再顶满一行。
- **三个示例卡改成等宽单行**：`做一份周报 PPT / 整理成 Excel 台账 / 写一份方案文档` 原来按内容宽度排，第三条换行成三行高的方块。现在三条等权重、单行、居中、统一内边距，文案缩短为 `周报 PPT / Excel 台账 / 方案文档`。
- **设置 → 关于新增「添加到桌面」**：点击调 `pinPageShortcut("chat", "anti-gravity code")`，老主包没有这个接口时按“不支持”提示，不抛 NoSuchMethodError。版本 1.9.9 · build 355。

---

## 26H2-12.35.0（versionCode 121）

- **清单新增 `RECORD_AUDIO`**：FE Agent 的语音输入要在应用进程里跑 `SpeechRecognizer`，运行时权限由插件自己向宿主 Activity 申请，主包只负责声明能力。未授予时插件提示并轮询授权结果，不会静默失败。

### anti-gravity code 1.10.0：谷歌兼容重写、语音输入、沙箱模式、联网与 SDK

- **谷歌兼容模式重写**：旧实现把密钥拼在 `?key=` 上，且不合并连续同角色轮次——Gemini 要求 user / model 交替出现，撞上就 400，这是“最基础的对话都跑不通”的根因。现在改成 `x-goog-api-key` 请求头、同角色轮次合并、开头 model 轮裁掉；请求体统一带 `generationConfig` 与 `safetySettings`（四类阈值 `BLOCK_NONE`），`v1beta` 404 自动换 `v1`，429 / 500 / 503 与超时各重试一次；`finishReason`、`blockReason` 翻成中文说明，空正文不再是“没有任何提示”。
- **谷歌思考开关**：`gemini 2.5` 系列默认先思考，思考 token 吃满输出额度后正文为空。新增 `googleThinking`（默认关，`thinkingBudget = 0`），服务商页可切；打开后按原来的推理想法执行。
- **语音输入**：输入卡片工具行新增「说话」，调进程内 `SpeechRecognizer`（zh-CN、带中间结果），识别结果追加到输入框，开始听写时的原文作为前缀保留。无识别器、无权限、网络失败各有独立提示。
- **朗读按钮状态修复**：`speaking()` 原来直接问引擎 `isSpeaking()`，引擎停播是异步的，点完「停止」仍短暂为真，按钮就卡在“停止”。改为自记 `active` 标志，`speak` / `playCloud` 置真，`stop` / `finish` / `fail` 置假，点一下立即回到「朗读 开 / 关」。
- **沙箱模式（第四种权限）**：`PERM_SANDBOX` —— 读写与命令全部锁在 `应用私有/files/agcode/sandbox`（Linux 内为 `/root/agcode/sandbox`），工作目录、相对路径、下载落点自动指向这里；`guard` 对沙箱外的路径直接拒绝并说明原因，`run_shell` 出现沙箱外绝对路径（`/tmp` 除外）先拦截并指出越界片段，通过后统一在沙箱内起跑。联网照旧可用。
- **功能栏改锚定小浮层**：权限 / 越界 / 思考 / 多模态 / 设定 / 模型等选项从铺满整屏的底部抽屉改成 `PopupWindow`，锚在按钮正下方弹出，右边缘与按钮对齐、越界由系统收回屏幕内，点外面即关。
- **联网能力**：新增 `web_search` / `web_open` / `web_download`。搜索默认必应（`cn.bing.com`，结果块 `li.b_algo` 同构解析），设置里可换谷歌、百度或带 `%s` 的自定义模板；抓回页面自行剥标签、解实体、处理 gzip 与 gb2312 / utf-8 编码，不引入第三方解析库。`web_open` 取正文最多 12000 字，`web_download` 上限 300MB，超限中止且不留半截文件。
- **Android SDK 工具**：新增 `android_sdk`，三个动作——`probe` 探测 `java / aapt / aapt2 / d8 / apksigner / zipalign / sdkmanager`；`install` 走发行版仓库（apt：openjdk-17-headless + aapt / aapt2 / apksigner / zipalign；apk：openjdk17 + android-tools）；`official` 下载谷歌 `cmdline-tools` 到 `/root/agcode/android-sdk` 并跑 `sdkmanager` 接受许可、装 platform-tools / platforms / build-tools。aarch64 上如实说明：谷歌 build-tools 的 `aapt2` / `d8` 只有 x86_64 版，能跑的是发行版那套，不假装装完就能打包。
- **新增三套内置技能**：`联网检索`、`打包与自测`、`沙箱`；`Android 工程` 第 5 步改为先 `android_sdk probe` 再按环境给打包路径。

### anti-gravity code 1.11.0：斜杠指令扩充 + 设置里直接开 Linux 终端

- **斜杠指令从 12 条扩到 25 条**：新增 `/term`（开终端）、`/perm`（权限面板，含沙箱）、`/sandbox`（本对话直接切沙箱）、`/dir`（换工作目录）、`/think`（思考强度）、`/tts`（自动朗读开关）、`/stop`（停掉正在生成的回复）、`/retry`（把上一条问题放回输入框）、`/copy`（复制最后一条回答）、`/search`（联网搜索模板）、`/sdk`（打包工具链检查）、`/version`（版本与构建号）。`/help` 与输入框里的 `/` 弹层同步显示全部条目。
- **设置 → Agent → Linux 环境新增「打开 Linux 终端」**：整屏终端页，`proot` 起 shell，屏幕区等宽等深底、可长按选中；顶栏显示运行状态与关闭键，快捷条给 `清屏 / 复制全部 / pwd / ls -al / apt 更新`，底部一行命令输入（回车即执行）。
- **终端实现**：底层仍是单次 `AgLinux.exec`，终端自己记 `cwd`，每条命令前 `cd` 回原位，所以 `cd` 能连续用；`apt` 强制 `DEBIAN_FRONTEND=noninteractive`；非零退出码单独标一行；输出上限 16 万字，超了从头部截断。
- **边界如实写清**：`vim`、`top`、`ssh` 这类要真 PTY 的交互程序跑不了——每条命令是独立进程，不接伪终端。返回键先收终端再退页面；浮层开着时也先收浮层。

### anti-gravity code 1.11.1：浮层定位与键盘遮挡

- **浮层位置改布局坐标计算**：上一版用窗口坐标算锚点，`sheetLayer` 从隐藏切可见的那一刻窗口位置还是旧值，算出来的位置落在按钮下方，接着就被输入框挡住。现在从按钮沿父视图累加 `getTop() / getLeft()` 到页面根，坐标只由布局决定；顶边 = 按钮上沿 − 面板高度 − 6dp，用 `Gravity.TOP` 摆，不再依赖 `bottomMargin` 的语义。
- **面板宽度给死区间**：`220dp ~ 300dp`。之前按测量宽度取，行是 `MATCH_PARENT`，量出来接近零，面板被压成 196dp，说明文字被迫折成三行。
- **去掉拖手**：小浮层不是底部抽屉，顶上那条把手去掉了，标题直接起头。
- **键盘遮挡输入框**：`windowSoftInputMode` 虽是 `adjustResize`，但主包走 edge-to-edge（`decorFitsSystemWindows = false`），窗口不会随键盘收缩，插件页仍占满全屏。现在插件自己监听 `getWindowVisibleDisplayFrame`：以「没键盘时」的差值为基线，键盘弹出后把差值补成页面容器的底部内边距，输入卡片和统计条一起抬到键盘上方；检测到窗口自己上移（adjustPan）时不再重复补偿，避免顶飞。Linux 终端页同一套逻辑。
- **面板之间可直接切换**：点另一个 chip 时先收旧的再开新的，不用点空白处关一次。

### anti-gravity code 1.11.2：点按钮完全没反应

- **根因**：1.11.1 里 `showSheet` 开头用 `sheetLayer.getHeight() <= 0` 判断「页面还没量好」，但 `sheetLayer` 平时是 `GONE`，被隐藏的子视图不参与测量，高度永远是 0。于是每次点击都走进 `post` 重试分支，重试后仍然是 0，无限循环——面板从头到尾没被加进视图树，表现出来就是「怎么点都不展开」。
- **改法**：判据改成页面自身尺寸（`getWidth() / getHeight()`），最多重试 3 次；仍拿不到尺寸就直接用 `DisplayMetrics` 的屏幕尺寸兜底，按钮坐标取不到时按「贴着输入卡片」的固定位置落，宁可位置不完美也不吞点击。
- **定位仍然只用布局坐标**：按钮上沿由 `getTop()` 沿父视图累加，面板顶边 = 上沿 − 高度 − 6dp，`Gravity.TOP` 摆放。

### anti-gravity code 1.11.3：「越界」改为单点切换

- **越界只有开、关两态，不值得为它开一层面板**：点一下直接翻状态并提示，chip 文案去掉箭头（`越界 开` / `越界 关`），开着时仍用强调色区分。原 `showScopeSheet` 删除，`setEscape` 合并进 `toggleEscape`。
- 其余 chip（权限 / 思考 / 多模态 / 设定 / 模型）保持「点开小浮层再选一项」。

### anti-gravity code 1.12.0：每轮思考可见 + 文字可选中 + 改动清单

- **思考卡按轮拆开**：以前一轮对话只有一张思考卡，正文一到就收起并冻住标题，后面的思考继续往这张收起的卡里写，看上去就像「只有第一次思考能看到」。现在每一步思考单独一张卡，紧挨在这一步的工具卡前面，按时间顺序交错；开始说话或开始调工具时本步收尾——收起、把这一笔的 token 数冻在标题上（`思考 N tok · 点开看`），下一步思考另开一张，不再续写。
- **正文文字都能长按选中**：渲染完回答后统一扫一遍正文子树，给非按钮的 `TextView` 开 `setTextIsSelectable`，标题、行内代码、步骤说明这类以前点不中的文字一并补齐；可点的行（展开、复制、朗读）保持原样。
- **回答下方列出本次改动**：`write_file` 落盘时把路径和增删行报给对话页（掐掉首尾公共行后算净增 / 净删，近似 `+a / −d`）；`office_create`、`android_project` 这类产物记为「已生成」。清单挂在回答末尾：标题写清「本次改动 N 个文件」，最多先露 3 个，多出来的点「展开全部」再看，再点收起。清单随消息一起存盘，重开对话仍然在。
- **浮层改回真机窗口坐标并夹紧**：按钮位置改用 `getLocationInWindow` 与页面窗口坐标相减得到，链路上任何一层滚动、任何一层容器偏移都算进去，不再自己累加 `getTop()`（那会把滚动偏移一起加进来，面板被推到屏幕外，表现就是「点了不展开」）。面板只向上长：底边贴按钮上沿，上方空间装不下就收高度自己滚；最终再把顶边夹在页面内，宁可贴边也不出屏。

### anti-gravity code 1.12.1：面板跑到屏幕中间

- **根因**：`showAgentsSheet()` 打开时没有设置 `sheetAnchor`，`showSheet` 只能回落到上一次留下的锚点（实际落到「权限」chip），于是「子智能体」面板按权限 chip 的位置算，落在了消息区中间。同样漏锚点的还有：模型面板、附件面板、语音/引擎/音色面板、会话搜索、token 占用面板。
- **改法**：每个面板自己声明锚点——子智能体（含详情页）贴 `子智能体` chip，token 占用贴统计条，模型贴模型名，语音三件套贴朗读 chip，附件贴输入卡片的加号，会话搜索贴顶栏搜索按钮；`showSheet` 在没有锚点时改用「贴着输入卡片」的缺省位置，不再借用别的按钮的旧锚点，也不再吞点击。

### anti-gravity code 1.13.0：手机里直接建工程、直接出 APK

- **能编了，不再把打包推给电脑**：新增 `android_build` 工具，一条命令走完 `aapt`（生成 R.java）→ `javac` → `d8`（.class 转 dex）→ `aapt` 链接资源 → `zipalign` → `apksigner` 签名，产物固定在 `<工程>/build/apk/app-release.apk`，并回报大小、包名、minSdk。
- **aarch64 上的真实障碍与绕法**：谷歌 build-tools 里的 `aapt2` / `zipalign` 命令行是 x86_64，手机上确实执行不了；但这条链只用得上 `d8.jar` 与 `apksigner.jar`——它们是 JVM 程序，与架构无关；`aapt`（v1）用发行版仓库或 Debian 的 arm64 单包；`android.jar` 只要下载 `platform-33_r02.zip`（腾讯镜像优先，官方源兜底）；JDK 用 openjdk-17（缺了退 11）。
- **`android_sdk bootstrap`**：一次装齐 JDK、aapt、`android.jar`、`d8.jar`、`apksigner.jar`，并生成签名密钥 `febug.jks`（RSA 2048 / 10000 天，口令 `android`）。`android_build` 发现缺件会自动先跑它。
- **Manifest 由工具补齐，不动原文件**：Gradle 靠 `namespace` / `defaultConfig` 注入的东西，aapt 得看到明文属性。构建时把 `app/src/main/AndroidManifest.xml` 复制一份到 `build/AndroidManifest.xml`，补 `package`、`uses-sdk`（minSdk / targetSdk 34）、`android:versionCode` / `versionName`；没有图标资源时自动去掉 `android:icon` / `roundIcon` 引用，避免链接阶段直接失败。
- **编译参数踩过的坑**：`javac -bootclasspath android.jar` 会把 JDK 的 `java.lang.invoke` 整个换掉，带 lambda 的代码直接报 `LambdaMetafactory` 找不到；改成 `-classpath android.jar` + `-source 8 -target 8`，lambda 交给 `d8` 去脱糖。
- **排错按退出码给**：20 资源、21 Java、22 dex、23 链接、25 签名，11–14 是缺件；输出尾部原样带回，不吞 `aapt` / `javac` 的报错。
- **技能与系统提示同步改口**：`Android 工程` 与 `打包与自测` 两套技能、`android_project` 的收尾提示都改成「直接 android_build」，删掉「手机上没有 aapt2/d8，别承诺出 APK」那类旧说法。

### anti-gravity code 1.14.0：能自己动手机 + 界面图标化

- **新增 `phone` 工具，Agent 直接操作手机**：动作用 `dump` 读当前界面（每个节点带文字、描述、id、中心坐标、可点 / 可输入标记），`tap` / `long_press` / `swipe` 走 `dispatchGesture`，`type` 往聚焦的输入框写字，`back` / `home` / `recents` / `notifications` 走系统动作，`open` 按应用名或包名拉起，`apps` 列出已装应用。坐标只从 `dump` 里取，一步一核对。
- **无障碍侧不弹界面、不收事件流**：主包新增 `AgentAccessService`（`AccessibilityService`，只留一个静态实例）与 `AgentAccessBridge`（同步 JSON 进、JSON 出的静态桥）。插件不引主包的类，按名字反射调用，主包或插件谁先升级都不至于直接崩。没开无障碍时统一回一句「去系统设置 → 无障碍 → File Explorer Agent 打开」，不假装点到。
- **悬浮控制条**：Agent 跑起来时，有悬浮窗权限就在屏幕上挂一条胶囊（脉动圆点 + AI），可拖动、松手吸边；点开是三个按钮：打断这一轮、收起浮窗、看进度。一轮结束自动消失。没权限就不显示，也不弹系统对话框。
- **设置页新增「手机操控」分组**：实时显示无障碍与悬浮窗状态，一颗按钮直跳无障碍设置，一颗直跳悬浮窗授权；下面写清能干什么、哪些动作会先问用户。
- **会话参数条加图标**：目录、权限、越界、思考、多模态、设定六个 chip 各配一个 24×24 线稿图标，带下箭头的改由图标承担，文案里不再挂 `▾`；越界仍是单点切换，没有箭头。模型名与朗读 chip 也补了 CPU / 喇叭图标。
- **回答下方操作行改图标、加到 6 个**：复制、朗读、重新生成、存成 Markdown（落 `Download/agent-answer-<时间>.md`）、系统分享、全选，34dp 方框、图标居中，长按给一句说明，不再是一排文字。
- **技能与提示同步**：新增「手机操控」技能；系统提示加一条 5.6，规定先 dump 再动手、坐标只取 dump、不可逆动作先问。
- **主包 12.36.0**：`versionCode 122`、`versionName 26H2-12.36.0`，Manifest 注册无障碍服务与 `agent_access.xml` 配置（可手势、可读窗口内容、报 viewId）。

### anti-gravity code 1.14.1：输入卡片不再顶出卡片 + 示例真的会换

- **发送键被挤出卡片**：底部那一行里，芯片各自写死宽度、又没有权重，屏幕一窄它们就按顺序把总宽推过卡片内宽，最后那个发送键直接被推到卡片右缘外，看着像键穿过了圆角。改法是把 `+ / Agent / 模型 / 说话 / 朗读` 收进一条带 `weight=1` 的芯片行，发送键单独占固定宽度留在最右；芯片行再窄也只在自己这一格里收，不再动发送键。顺手把卡片左右内边距加到 12dp、发送键与朗读之间留 7dp，圆键整颗落在圆角里。
- **输入框内的图标撤回**：图标整套只给输入框上面那条会话参数栏，模型名与朗读不再带小图标，回到纯文字（朗读的开关状态仍在文案里）。
- **三个示例改成 2500 种组合、每次新对话重抽**：例子从写死的三条换成 `AgIdeas` 现场组合——100 个对象（周报、台账、简历、分镜表……）× 25 种产物（PPT、表格、文档、流程图、看板……）= 2500 种，每次新开对话抽三条不重样的；点一下填进输入框的是一句能直接发出去的话（「帮我做一份<对象>，出成<产物>。」），不再只是三个名词。

### anti-gravity code 1.14.2：悬浮条改顶栏，能看见它在干什么

- **从可拖胶囊改成整宽顶栏**：横条贴在屏幕最上沿（避开状态栏高度），左右通到底、只有下边两个圆角，收起态一行：脉动圆点 +「AI 正在操作」+ 当前这一步在干什么 + 打断 / 收起两个键。不再需要拖来拖去，也不再挡在对话中间。
- **能读到实时动作**：Agent 每走一步，`onStatus` 同时喂给顶栏一句人话——`读屏：找可点的位置和输入框`、`点击 (540, 1200)`、`打开「微信」`、`往输入框里打字`、`编译 APK`、`写入 /sdcard/…` 这类，不再是「调用 phone」这种工具名。
- **最近几步可展开**：点当前动作那一行（或右边的 ⌄）展开最近 5 步流水，最新一条高亮，能一路看清它点了哪里、翻了哪屏；再点收起。
- 状态文案口径同步：设置页里「跑起来会挂一条按停胶囊」改成「屏幕顶上会挂一条状态栏」。

### 12.36.1 主包 / anti-gravity code 1.14.3：插件页的返回键要先过插件

- **主包新增 `PluginBackGuard` 与 `PluginBackRouter`**：插件页的 View 想自己管返回就实现这个接口，宿主按下返回时先问它一句，它返回 true 就吃掉这次返回、页面不关；返回 false 才真的退出到文件列表。`PluginPageScreen` 在页面在屏期间挂上、离屏时摘掉，换页不会留着上一页拦返回。
- **插件侧防误触**：`AgPage` 实现该接口——浮层开着先关浮层，抽屉开着先收抽屉；都关完了要求 **2.5 秒内连按两次返回** 才退出，第一次按只弹一句「再按一次返回，退出到文件列表」。滑动手势返回与三键导航走的是同一个回调，一样要两次。
- 版本对齐：插件 `min_fe_version` 提到 `26H2-12.36.1`，旧主包缺少这个接口时不至于加载到一半直接崩。

### anti-gravity code 1.14.4：Gemini 工具 schema 缺 items 导致的 400

- **报错**：`GenerateContentRequest.tools[0].function_declarations[9].parameters.properties[sheets].items: missing field`，同一处还有 `slides`。工具表是手写拼的，`props()` 只写了 `type` 和 `description`，`type: "array"` 没带 `items`；转成 Gemini 的 function_declarations 时原样照搬，谷歌那边整条请求 400。
- **核对下标**：按 `AgTools.schema(true)` 的真实顺序打出来，`function_declarations[9]` 就是 `office_create`（0 list_dir / 1 read_file / 2 write_file / 3 make_dir / 4 move_path / 5 delete_path / 6 search_files / 7 stat_path / 8 run_shell / 9 office_create）。
- **补全而不是删参数**：新增 `AgSchema`，在 `tool()` 生成 schema 时递归补 items——
  - `sheets`：对象数组，补 `name`(string)、`rows`(二维数组，单元格 anyOf string/number)、`widths`(number 数组)，`required: ["rows"]`；
  - `slides`：对象数组，补 `title` / `subtitle` / `bullets`(string 数组) / `notes`；
  - `blocks`：对象数组，补 `h1` / `h2` / `p` / `quote` / `bullets` / `pagebreak` / `table`(含 `head`、`rows`)；
  - `task_group.tasks`：对象数组，补 `name` / `goal` / `model` / `context`，required 收 `name`、`goal`；
  - `ask_user.options`：`anyOf` 收「纯字符串」与「{label, description}」两种，不留空 items。
  - 递归覆盖 `properties` / `items` / `anyOf` / `oneOf` / `allOf` / `additionalProperties` 的每一层，嵌套数组（表格的二维行）也会补。
- **发请求前体检**：`googleAgentBody` 组完 `function_declarations` 后调 `AgSchema.inspect`，逐层查「数组缺 items、节点缺 type、anyOf 分支为空、出现 $ref」，一有就抛错并列出 `工具名.parameters.sheets.items` 这样的完整路径，**请求不发出去**；同时 `Log.d("AgApi", "Gemini tools = …")` 打印整段 tools 便于对照。
- **回归**：用 `org.json` 在桌面跑离线校验——真实 23 个工具全部通过体检；故意去掉 `sheets.items` 能报出 `office_create.parameters.sheets.items：数组缺 items`；`AgOffice` 分别生成只带 sheets 的 xlsx、只带 slides 的 pptx、两者都带的 pptx、只有 blocks 的 docx，产物结构与大小正常。测试脚本收进 `test/schema/`。
- 连续同角色合并（`appendContent`）、工具回包顺序（assistant 的 functionCall → user 的 functionResponse）、以及重试策略都没动：400 本来就不重试，schema 问题现在在本地就拦住，不会产生重复请求。

### anti-gravity code 1.14.5：Gemini 报 Duplicate function declaration

- **报错**：`Duplicate function declaration found: mcp__mt___mt_file_transfer_create_`，同名工具在 `function_declarations` 里出现两次，Gemini 整条 400。跟网络、Key、模型无关。
- **能撞名的四个来源，逐个堵住**：
  1. **同一台 server 加了两遍**（同 URL、同名字、同令牌，id 不同）：`AgMcp.schema()` 先按「地址 + 名字 + 令牌」去重，第二份整台跳过，记一条「server 配置重复」。
  2. **分页把同一个工具吐两次**：`refresh()` 收工具时按原始名字去重再写缓存，不会出现「刷新变成追加」。
  3. **名字太长被硬截断**：`slug()` 原来把 server / tool 各截到 24 字符，`qualify()` 再截到 64——`mt_file_transfer_create_*` 这一族截完就变成同一个名字，这正是本次报错的成因。现在 `slug()` 不再截断，`qualify()` 超过 60 位时用「前 55 位 + 4 位内容哈希」，既短又不会把不同工具并成一个。
  4. **内置与 MCP 撞名**：`AgTools.schemas()` 合并时按最终名字去重，内置优先；撞车写进 `schemaConflicts`，并用 `Log.w("AgTools", …)` 打出「工具名 + 双方来源」，不静默覆盖。
- **发送前体检加两项**：`AgSchema.inspect` 现在除了缺 items / 缺 type / 空 anyOf / $ref，还会查「工具重名」和「工具名不合法（含空格、中文、超 64 位）」；命中就抛错并报 `mcp__…：工具重名（出现不止一次）`，请求不发出去。
- **历史调用不受影响**：去重只删「名字完全一样」的后出现者，保留的名字与旧历史里的 functionCall / functionResponse 同名，调用照样能对上；`googleAgentBody` 另外核对历史里用过的工具名是否还在本轮声明中，缺了会 `Log.w("AgApi", …)` 提示。连续同角色合并、tool 回包顺序、重试策略均未改动。
- **离线回归**：`test/schema/DupTest.java` —— 重复声明能报 `mcp__mt___mt_file_transfer_create_：工具重名`；中文/空格名字报「不合法」；两个只在末尾不同的超长工具名补全后分别是 `…_bca2` 与 `…_c838`（不再相同）；23 个内置工具照旧全部通过体检。

### anti-gravity code 1.14.6：操控胶囊只在该出现时出现 + 手机操控要用户点头 + 省 token

- **胶囊（改回胶囊，不再整条横幅）**：`AgOverlay` 从「贴满屏幕顶部的横条」改成居中的一颗胶囊——脉动圆点 + 这一步在干什么 + 停止 / 收起，宽高随内容，最多 172dp 后省略；点文字或小箭头展开最近 5 步的流水，是胶囊下面一张独立小卡，也只占内容宽度。
- **只在真动屏幕时浮出**：去掉「一开跑就挂横幅」的逻辑，改为 `phone` 工具真要执行前由 `AgAgent` 发一次 `onPhone` 回调才创建胶囊；写文件、跑命令、编译、搜索全程不出现。任务结束、出错、用户点停止都会收掉。
- **手机操控要用户点头**：设置 → 手机操控新增「谁能让它动手机」三档——关闭 / 我要求时（默认）/ 总是允许。默认档下，`AgTools.phone()` 先看这一轮用户的话里有没有明确让你动屏幕（「帮我点」「打开某个应用」「读一下当前界面」「输入框」「通知栏」等），没有就**直接拦下**并回一句「先问用户要不要你来点」，模型只能回来问；`status` 查状态不受此限。「关闭」一律拒绝，「总是允许」适合连着跑整流程。
- **工具描述与系统提示同步收紧**：`phone` 的描述写明「只在用户明确要求或任务必须点屏幕时用」；系统提示第 9 条重写，带上默认策略被拦就先问；付款、发消息、删东西、改设置仍然要先问。
- **省 token（这一轮实打实在减）**：
  - 系统提示整段重写，把原来 5.1～5.6 的冗长解释压成 11 条短规则，同一批信息少说约三分之一的话。
  - `dump` 结果在插件侧压一遍（`compactTree`）：没文字、没描述、没 id、不能点的容器行全丢掉，单行超 130 字截断，重复行去掉；实测 8 行界面树压到 4 行，保留下来的正是坐标和可点位置。
  - `dump` 默认节点数 260 → 120。
  - 单个工具结果回传给模型的上限 12000 → 8000 字符。
  - 历史消息按字符预算回带：只发最近约 24000 字的旧消息（并从一条用户消息开始），长对话不必每轮把所有历史重发一遍。

### anti-gravity code 1.14.7：斜杠命令补齐到 35 条 + 内置技能扩到 26 套

- **命令从 24 条扩到 35 条**，对齐 DSH 那套（compact / export / feedback / goal / permission / plan / steer / docs / skill / new），并按手机场景补了 fork、cost、tools：
  - `/compact`：把较早的消息交给当前模型压成 ≤400 字要点，写进这条对话的「早期摘要」，之后每轮随系统提示带上；原始消息只留最近 4 条，界面插一条过程卡说明压掉了多少条。
  - `/export`：整段对话（含目标、模型、过程卡）写成 `Download/agent-chat-时间.md`，同时复制一份到剪贴板；落盘失败才退回纯剪贴板。
  - `/goal 内容`：设一条长任务目标，每轮都对照；不带参数弹出当前目标与「清掉目标」，目标写进对话、重启还在。
  - `/plan`：计划模式开关，开着时只给方案、步骤、风险与验收标准，不写文件、不跑命令、不开子智能体；参数条的「思考」芯片会跟一个「· 计划」。
  - `/steer 内容`：正在跑的时候把这句话插到下一步开头，不打断当前这一轮（`AgAgent.steer` 用队列，在每步开始前并入消息）。
  - `/docs`、`/skill`：一键把「写 docs / 存技能」的要求填进输入框并切到 Agent 模式。
  - `/feedback`：把版本、模型、协议、权限、目录、环境、手机操控状态、机型拼成诊断块复制走。
  - `/fork`：整段复制成新对话（深拷贝消息与图片、目标、计划状态），原对话不动。
  - `/cost`：这条对话累计输入 / 输出 token。
  - `/tools`：列出这一轮真正会发给模型的工具名，另标 MCP 台数。
  - `/permission`：`/perm` 的别名。
- **命令能吃参数**：`executeSlash` 先切第一个空格，`/goal 把截图按月归类` 这种写法在 Agent 与对话模式都能直接执行；斜杠列表与发送入口都按命令名匹配。
- **内置技能 10 套 → 26 套**：新增 PPT 演示、Excel 表格、PDF 处理、图片处理、代码审查、调试排错、Git 工作流、文案写作、翻译、数据可视化、正则表达式、Shell 脚本、学习讲解、会议纪要、网页抓取、文件整理。每套写清「先看什么、用哪个工具、产出什么、做不到怎么说」，不写空话。
- **技能名单省 token**：系统提示里的技能段从「名字 + 说明」改成只报名单，说明留给 `list_skills`、手册留给 `use_skill`；26 套技能列出来仍比原来 10 套带说明更短。
- 对话数据新增 `goal` / `planOnly` / `memory` 三个字段，随对话一起存，旧对话读进来按默认值补。

### anti-gravity code 1.14.8：原生模型直接生图、生视频

- **先认能力**：新增 `AgCaps`，按模型名判断能不能原生出图 / 出片——生图认 image / imagen / gpt-image / dall-e / seedream / flux / qwen-image / kolors / cogview 这些，生视频认 veo / sora / seedance / kling / hailuo / runway / pika / vidu / wan2 这些。模型选择面板里，能生的那条会跟一个「生图」「生视频」小标签。
- **Agent 两个新工具**：
  - `image_create`：prompt + size（1024x1024 / 1024x1536 / 1536x1024）+ count（1–4），走 OpenAI 的 `/images/generations`（b64_json 或 url 都收；中转不认 response_format 时自动去掉重试一次）或 Gemini 的 `generateContent`（`responseModalities=["TEXT","IMAGE"]` 取 inlineData）。
  - `video_create`：prompt + seconds（2–20），走 Gemini Veo 的 `predictLongRunning` + 轮询 operation + 下载 mp4，或 OpenAI `/videos` 建任务 → 轮询 → `/videos/{id}/content` 取片；最长等 12 分钟。
  - 产物都落在**工作目录/generated/**，文件名带时间戳，重名不覆盖。
- **不装懂**：模型不支持时两个工具直接报错并指出该换哪类模型（附具体系列名），不会退化成「用代码画一张」还说是生图。
- **对话里也能直接用**：新增 `/image 画面描述`、`/video 镜头描述`，两种模式都能跑；出图后回答里直接嵌 `![生成图](路径)`，`AgMd` 现在认本地图片语法，按比例铺满宽度显示，点一下看路径。
- **工具卡也带预览**：`image_create` 成功后在步骤卡下面铺一张缩略图，不用去文件管理器翻。
- **系统提示按能力分支**：支持生成的模型会被告知「要图用 image_create、要片用 video_create，别用文字描述代替、别用 write_file 拼假图」；不支持的模型被告知如实说明要换哪种。
- **技能补第 27 套**「原生生图生视频」：写清 prompt 该包含什么、尺寸与时长范围、被安全策略拦了怎么说、怎么把图嵌进回答。

### anti-gravity code 1.15.0：Web 版（AG Code Web）

- **一个命令起服务**：在 AG Code 页面的 Linux 终端里敲 `ag-code web`（`AG Code Web` 也认），直接在插件进程里起一个 HTTP 服务，默认端口 **8678**，被占用就往后顺延；打印两条地址——手机自己用的 `127.0.0.1` 和同一 Wi-Fi 下电脑用的局域网地址，都带 `?t=token`。`ag-code web 9000` 换端口，`ag-code web stop` 停掉。也可以在对话里发 `/web`，把地址直接落进消息里。
- **不是另一个后端**：服务跑在客户端进程里，会话、模型、工具、权限、文件都还是手机上那一份。页面只是遥控器——客户端一关，端口跟着断；页面刷新会明确提示「客户端没打开」。
- **页面能力**：流式正文、思考片段、工具步骤逐条冒出来、改动清单、本地图片直接显示（`/api/file` 只放图片/视频/文本，其它扩展名一律拒）；对话列表抽屉、新建/切换对话、停止按钮；手机窄屏顶栏收成图标，桌面宽度居中 820。
- **协议**：自己写的一小层 HTTP/1.1（Android 上没有 `com.sun.net.httpserver`，也不想为这点事引库），只支持 GET/POST、`Content-Length`、连接用完即关；`/api/send` 用 SSE（`text/event-stream`）把事件推给浏览器。
- **安全**：所有接口都要 token，16 字节随机、每次启动重生成；没带 token 只回一张提示页，不吐内容。文件接口限制扩展名与 80 MB 上限。
- **与手机端互不打架**：手机端正在跑一轮时网页发送会被 409 挡回；网页跑的一轮结束会写进同一条对话并刷新手机界面，权限确认、ask_user 选择框仍然弹在手机上。
- 终端横幅加一行 Web 版说明；对话命令表新增 `/web`（共 38 条）。

### anti-gravity code 1.15.1：Web 版支持多实例

- **`ag-code web new [端口]`**：再开一个 Web 实例，端口就是你给的那个（不给就从 8678 往后找空位）。新实例有自己的 token，不挤掉已经在跑的那个。
- **同一个端口不会重复开**：`ag-code web 9000` 如果 9000 已经在跑，直接把它的地址再打印一遍；要新开必须显式写 `new`。
- **`ag-code web list`**：列出所有实例的端口和 token 前 8 位。
- **`ag-code web stop [端口]`**：不带端口全停，带端口只停那一个。
- 多个实例互相独立（端口、token 各一套），但接的是同一个客户端：会话、模型、正在跑的一轮都是共享的，手机端在忙时哪个实例发都会被挡回。
- 启动提示里会写清「现在一共几个实例」，`/web new 9000` 也能用。

### anti-gravity code 1.15.2：Web 端界面重做

- **整页重做**：深色 slate 底 + 天蓝高亮，左侧 288px 会话栏（≤860px 收成抽屉 + 遮罩），顶栏状态胶囊（手机在线 / 手机端在跑 / 正在跑），消息改成头像 + 卡片、用户气泡右对齐。图标全部取客户端 logo（`/icon.png` 同时当 favicon、侧栏标、助手头像、空状态图）。
- **输入框上方参数条**：模型 / 思考 / 多模态 / 权限 / 计划 五枚 chip，点开是贴着 chip 的浮层，屏幕上下都不够就翻面，窄屏自动夹在视口里。
- **Web 里能换模型**：模型浮层按服务商分组列出，标注「使用中」，支持生图/生视频的模型带能力标签；选中即 `POST /api/model`，和手机端改的是同一份配置（会话继承当前 provider 的模型）。思考 0/1/2、多模态开关、权限四档（只读/需确认/全部/沙箱）、计划模式走 `POST /api/setting`，状态实时回吐。
- **修掉的四个 bug**：① 12 秒轮询原来无条件重建整个消息 DOM，导致滚动条往下掉、画面闪——改成按「对话 id + 条数 + 末条角色/长度 + 改动长度」签名比对，只有真变了才重绘；② 中文输入法选词时按回车会误发——加 `isComposing` / `keyCode 229` 判断；③ 流式结束后取一次 `/api/state` 可能还是旧数据，页面留下半截卡片——改成 `waitFresh()` 轮询到末条是 assistant/trace 再落地；④ 窄屏顶栏溢出——消息区、输入框、chip 全部按视口收敛（实测 390 宽 `scrollWidth=390`）。
- **正文渲染补全**：标题、有序/无序列表、引用、分隔线、行内代码、代码块（带语言识别与「复制」）、链接、本地图片（走 `/api/file`）；回答、「复制回答」与代码块复制都有回执提示。
- **流式过程更清楚**：一条状态行跟着阶段变（正在想 → 正在动手 → 在写回复），工具步骤逐条追加、失败标红，思考片段可折叠，收尾时状态行自动收掉；离开底部会出现「有新内容 · 到底部」。
- **空状态**：四张建议卡（整理 Download / 查磁盘空间 / 写个 APK / 读文档做摘要），点了直接填进输入框再改。
- **接口新增**：`/api/model`（切 provider + 模型）、`/api/setting`（think/vision/perm/plan）、`/icon.png`（免 token，PNG）；`/api/state` 补 `providers`（含每个模型的 `cap`/`on`）与 `chat.think/vision/perm/permLabel/plan/model`。
- **构建**：`build.py` 先跑图标流程（白底去透明、裁切、缩到 192），再把 PNG base64 塞进生成的 `AgWebPage`，页面与图标同包，不额外读文件。

## 26H2-12.37.0（versionCode 124）：插件开发指南按当前接口重写

- **指南整体对齐 12.36.1**：前言从「API 与 10.17 完全一致」改成列出 12.27 之后补的七项接口（自绘页面、appContext、readResource、pickFile、execShell、pinPageShortcut、PluginBackGuard），并说明老插件不需要重编。
- **第 5 章能力表补齐**：Yesterday 从 9 项改成 11 项，补上 `sidebar_page` 与 `shell_exec`；写清 `shell_exec` 不是 root、`sidebar_page` 只管侧栏能不能挂自绘页。
- **第 7 章接口参考重写**：13 个方法逐个给签名、线程和坑——`appContext` 能拿什么、拿它弹 Dialog 会 `BadTokenException`；`pickFile` 与 `openFileSelector` 的分工；`readResource` 只能读包内条目；`execShell` 的 HOME / PATH / 20 秒默认超时 / 5 分钟上限 / 输出各截 256 KB / 无 PTY；`pinPageShortcut` 的三个返回值。
- **manifest 字段说明修正**：`version` 必须是点分数字（1–5 段、每段 ≤4 位，可带 v 前缀），不再是「字符串、建议 1.0.0」；`min_fe_version` 现在同时认 Beta 与正式版两种写法，比较等级为 Beta < 正式版 < 只写半年，并给出「写你实际编译对照的版本」的建议。
- **第 16 章重写**：10.18 → 12.36.1 的接口增量按版本列成表；宿主新增功能逐个标「插件能不能用」（压缩加密、网络位置、DEX、回收站、安装器、播放器、无障碍全部不能）；行为变化补上插件页自动退场、能力名中文化、图标只用于侧栏与快捷方式。
- **新增第 17 章「自绘页面、返回键与桌面快捷方式」**：为什么只开 View 不开 Compose（R8 改名导致 `NoClassDefFoundError`）、`FEPluginViewPages` + `PluginPageControl` 骨架、`PluginBackGuard` 的「连按两次返回」写法、`pinPageShortcut`，以及四个常见翻车点（appContext 弹窗、WindowInsets、子线程改 View、持有已关页面的引用）。
- **第 12 / 13 / 14 章同步**：删掉「没有 Context、没有 View、不能自定义界面」这类已经过期的硬限制，改成「能做到的」清单；发布检查表补 execShell 超时、页面引用清理、返回键回调、icon.png；FAQ 修正图标、Toast、设置页三处旧答案，补「能不能自己画一整页」。
- **解析测试与阅读分组跟着改**：`PluginGuideParseTest` 期望 21 个章节（引言 + 0~17 + 附录 A/B），`GuidePart` 的「版本变化与附录」范围放到 16..17，避免第 17 章掉进「起步」组。
- **仓库旧文本标注过期**：`docs/plugin-dev-guide.txt` 顶部加说明，列出 10.30 之后新增的接口与清单规则变化，指出最新版在 `app/src/main/assets/docs/plugin-guide.md`。
- **`THIRD-PARTY-NOTICES.md` 重写为完整清单**：按语言与基础框架、界面与图标、压缩归档、安装签名权限、网络位置、媒体文档、代码/DEX/脚本、凭据加密、其他格式九组登记运行时与原生组件（53 项，逐条带版本与许可），另列图标素材、仅测试、可选运行包、构建工具链；补许可分布总览、自研部分边界（`fluent-ui`、3D 预览、压缩加密、插件框架、Web 版）、Termux 包归属、维护规则（新增或升级依赖必须同提交登记，原生 `.so` 要说明可替换方式）。
- **本文件末尾新增「版本沿革与阶段划分」**：把主包 26H2Beta1 → 12.37.0（versionCode 6–124）的逐版本细节压缩成五个阶段表，并写清版本号规则，便于从「哪个版本加了什么」快速定位到上面的逐条记录。只记主包。

---

## 版本沿革与阶段划分

本节只管主包 `com.explorer.apk`：把它从 Beta1 到 12.37.0 的走向按阶段归纳，逐条细节仍看上面各版本的记录。versionCode 从 6 连续排到 124，中间没有跳号；末尾几节因为补发与回滚，标题在文件里的先后不等于编号顺序（例如 12.24.0 写在 12.23.x 前面），以 versionCode 为准。

### 阶段一：26H2Beta1 – Beta10（versionCode 6–15）——先把文件管理器做扎实

- 定位一开始就是「Windows 11 资源管理器的 Android 版」：列表、多选、右键菜单、Win11 风格「另存为」、回收站、桌面快捷方式。
- 压缩一次铺到 12 种格式（7Z / ZIP / TAR / TAR.GZ / TAR.BZ2 / TAR.XZ / TAR.ZST / TAR.LZ4 / GZ / BZ2 / XZ / ZST），libarchive 做主力，commons-compress / junrar 兜底。
- Root 模式：检测到已授权的 su 才出现「进入 Root 模式（重启应用）」。
- 装 APK 从 `ACTION_VIEW` 广播换成 Ackpine 的 PackageInstaller 会话。
- Beta7–Beta9 做 APK 逆向与改包：扩展名 + 魔数双判定、dex / arsc / axml 解析、外部工具桥、五步改包面板（解包 → 编辑 → 打包 → 对齐 → 签名）。
- Beta10 上真实 PTY 终端（`openpty → fork → setsid → TIOCSCTTY`，xterm.js 渲染），10.1 补入口，10.2 多选重做。

### 阶段二：Beta10.1 – Beta10.30（versionCode 16–45）——把「能看的格式」补齐

| 版本 | 关键能力 |
| --- | --- |
| 10.3 – 10.4 | 已安装应用管理；给别的应用当文件选择器，终端组件化 |
| 10.5 – 10.7 | 选择器长按多选、文件夹可选；版本号改成运行时读 `PackageManager`；内置 MCP 服务器 |
| 10.11 | VectorDrawable 双模式预览（先判根标签再决定进不进矢量预览） |
| 10.12 | **FEP / NFEP 插件框架落地**：Yesterday + Ftjao 两个加载器、9 项能力、DexClassLoader、插件管理页 |
| 10.13 | 插件 `showDialog`；示例插件与开发文档 |
| 10.16 | 插件可禁用、可删除（`PluginHost.remove` 先 `onUnload` 再丢 context） |
| 10.17 | **Ultraf**：Yesterday 的 QuickJS 脚本子模式；内置 3D 模型预览 |
| 10.19 – 10.22 | 压缩加密从「假的」修到按规范自写 AES，再用另一套实现反向验证；压缩包当文件夹用 |
| 10.23 | 网络位置：SMB / SFTP / WebDAV |
| 10.24 | DEX 041、多 dex、字符串替换、差异导出；SQLite 编辑器 |
| 10.25 | 侧栏固定文件夹真正落偏好；回收站 |
| 10.26 | Minecraft 模组 jar 缩略图 |
| 10.27 | `.apk` / `.apks` / `.apkm` / `.xapk` 统一走 PackageInstaller 会话 |
| 10.28 – 10.30 | 安装包图标、更多文件格式、内置 ExoPlayer 播放、自研 3D 预览修黑屏 |

### 阶段三：Beta10.31 – Beta11.13（versionCode 46–59）——从「工具」走向「系统」

- 10.31 起内置 I18N（`Lang` 按系统区域判定，简中 / 繁中 / 英 / 日 / 俄），11.x 覆盖全应用。
- 11.3 – 11.5 动效 spring 化并分横竖屏两套、动画收敛；搜索跨卷并行。
- 11.7 搜索结果按 Windows 11 资源管理器重做。
- 11.8 – 11.9 终端按 Termux 补 PTY、多会话、root 会话、彩色输出、脚本入口、两行快捷键盘。
- 11.10 – 11.11 Python 运行包改为「终端里按需下载」，修条目路径非法导致的安装失败。
- 11.12 插件开发指南进应用（仓库 txt 转结构化 md，分章阅读）。
- 11.13 收尾阶段；12.1 起版本号从 `26H2Beta11.x` 换成正式写法 `26H2-12.x`。

### 阶段四：12.1 – 12.26（versionCode 60–112）——正式版号之后

| 版本 | 关键能力 |
| --- | --- |
| 12.2.0 | 内置 Office 预览（DOCX / XLSX / PPTX）：`java.util.zip` + `javax.xml` 自解析，不引 POI |
| 12.4.x | 预览窗格 / 细节窗格（Alt+P / Alt+Shift+P）、完整键位表 |
| 12.13.0 – 12.13.1 | 签名链路根因修复 + `CrashCenter` 崩溃存证（保留最近 12 份），再收一轮闪退 |
| 12.14.x | 终端补 Windows 风格命令集；apktool 适配进内置终端 |
| 12.15.0 | 地址栏左侧「…」列出最近打开的文件夹 |
| 12.16.0 – 12.21.2 | 航天彩蛋反复迭代：徽章 → 入轨模拟 → 可算的物理 → 总装转场 → 整段重写 → 换回仿系统彩蛋 → 摇杆航行 |
| 12.21.3 – 12.22.2 | 应用私有目录按 MT 的路子重做（最终落成 SAF）；列表里的图片 / 视频改用真缩略图；音乐封面当图标 |
| 12.23.0 – 12.24.0 | 14 套桌面小部件用 Canvas 直接画位图；12.24.0 整体重做，修文字互压与拉伸 |
| 12.26.0 | 修「表格又被当文本打开」的回归 |

### 阶段五：12.27 – 12.37（versionCode 113–124）——插件接口长起来

| 版本 | 主包侧变化 |
| --- | --- |
| 12.27.0 | 新能力 `sidebar_page`：`SidebarItem` 加 `pageId` / `frameless`，内置插件可返回 Composable 整页 |
| 12.28.0 | `FEPluginViewPages`（View 版自绘整页）+ `PluginPageControl`、`pageId` 对外、`appContext`、`readResource`；修 `FeVersion` 认不出正式版号 |
| 12.29.0 | `pickFile(listener)` 取代 `subscribeFileSelected`；能力名在管理页中文化；修「选文件把插件页顶掉」 |
| 12.30.0 | 修插件对话页加号无反应；多服务商 / 多模型 |
| 12.31.0 | `execShell` + `shell_exec`：插件能跑非 root 的 sh（HOME / PATH 由宿主给，默认 20 秒超时） |
| 12.34.0 | `pinPageShortcut`：插件页可钉到桌面，取包内 `icon.png` 做图标 |
| 12.36.0 | `AgentAccessService` + `AgentAccessBridge`：无障碍读屏 / 点屏，插件按名字反射调用 |
| 12.36.1 | `PluginBackGuard` / `PluginBackRouter`：返回键先问在屏插件页，页面可吃掉这次返回 |
| 12.37.0 | 插件开发指南按 12.36.1 真实接口重写；`THIRD-PARTY-NOTICES.md` 补成完整清单；本节落地 |

### 版本号怎么排

- 主包 versionName 是 `26H2-<主>.<次>.<补>`，versionCode 从 6 起线性递增，当前 124；`min_fe_version` 与 `FeVersion` 同时认 `26H2Beta10.13` 和 `26H2-12.36.1` 两种写法，比较等级为 Beta(0) < 正式版(1) < 只写半年(2)，段数上限 6、单段上限 9 位。
- 发布物命名 `File-Explorer-26H2-<版本>.apk`；同一应用签名证书（SHA-256 `0a0668…9063`）保持不换，才能覆盖安装。
- 插件版本号自成一套（`<主>.<次>.<补>`，写进 `manifest.fep`），由插件自己的打包脚本维护，不在本文件范围。
