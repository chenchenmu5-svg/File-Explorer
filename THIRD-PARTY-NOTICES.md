# 第三方组件与素材许可

本项目主体以 MIT 协议发布（见 `LICENSE`）。本文件逐条登记主包 `com.explorer.apk` 用到的全部第三方内容：随 APK 分发的运行时与原生库、图标素材、只在测试里用的库、用户主动下载的可选运行包，以及构建工具链。登记范围只限主包，插件不在本文件内。

- 对应版本：**26H2-12.37.0（versionCode 124）**
- 核对日期：2026-12-21
- 版本与坐标的唯一来源是 `app/build.gradle.kts`、`fluent-ui/build.gradle.kts`、`settings.gradle.kts`、`app/src/main/jniLibs/`；本文件与之一致才算数。
- 主包各版本的功能沿革与阶段划分见 `CHANGELOG.md` 末尾的「版本沿革与阶段划分」。

## 一、许可分布总览

| 许可 | 落在哪 | 需要做什么 |
| --- | --- | --- |
| Apache-2.0 | 绝大多数 AndroidX / Kotlin / Apache / Media3 / Ktor 组件 | 保留版权与许可文本、NOTICE（若有）；改动过的文件需标注 |
| MIT / ISC / Public Domain / PSF-2.0 | TreeSitter、QuickJS、BouncyCastle、xz、libsodium、CPython、pip | 保留版权与许可文本 |
| BSD-2-Clause / BSD-3-Clause | libarchive、PDFium、dexlib2、baksmali、CMake | 保留版权与许可文本，不得用原作者名义背书 |
| MPL-2.0 | dav4jvm、LazySodium | 文件级弱 copyleft；未改动源文件即按原样分发 |
| LGPL-2.1-or-later | 7-Zip 可执行文件（`lib7zz.so`） | 以独立进程调用，可用重新编译的版本替换 |
| UnRAR License | junrar、7-Zip 的 RAR 解压代码 | 只能解压 RAR，不得用于开发 RAR 压缩器 |
| GPL-2.0 with Classpath Exception | desugar_jdk_libs、JDK 17（仅构建） | 按 Classpath 例外与项目代码链接 |
| EPL-1.0 / JSON License | JUnit、org.json | 仅测试使用，不随 APK 分发 |

登记范围：运行时与原生 53 项、图标素材 2 类（另有本项目自绘若干）、仅测试 2 项、可选运行包 4 项、构建工具链 7 项。

## 二、运行时与原生组件

### 2.1 语言与基础框架

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| Kotlin Standard Library | 2.2.10 | Apache-2.0 | 语言运行时 |
| kotlinx-coroutines-android | 1.9.0 | Apache-2.0 | 协程与异步 IO |
| AndroidX Core KTX | 1.15.0 | Apache-2.0 | 基础框架 |
| AndroidX Activity Compose | 1.10.1 | Apache-2.0 | Activity 与 Compose 集成 |
| AndroidX Lifecycle Runtime Compose | 2.9.0 | Apache-2.0 | 生命周期感知 |
| kotlinx-serialization-json | 1.9.0 | Apache-2.0 | 模组元数据、配置序列化 |
| desugar_jdk_libs | 2.1.5 | GPL-2.0 with Classpath Exception | Java 8+ API 兼容（minSdk 26） |

### 2.2 界面与图标

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| Jetpack Compose UI | 1.9.0 | Apache-2.0 | 界面基础 |
| Jetpack Compose Foundation | 1.9.0 | Apache-2.0 | 布局与手势 |
| Jetpack Compose Animation | 1.9.0 | Apache-2.0 | 动效（Fluent 组件库依赖） |
| Jetpack Compose Material3 | 1.3.2 | Apache-2.0 | 底层组件，视觉走自研 Fluent |
| Material Icons Extended | 1.7.8 | Apache-2.0 | 图标基底 |
| Compose UI Tooling Preview | 1.9.0 | Apache-2.0 | 预览注解 |
| Haze | 1.6.10 | Apache-2.0 | Android 12+ 背景模糊 |
| Coil（coil-base） | 2.7.0 | Apache-2.0 | 模组图标解码 |

### 2.3 压缩与归档

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| Apache Commons Compress | 1.28.0 | Apache-2.0 | zip / tar 读写 |
| Apache Commons IO | 2.20.0 | Apache-2.0 | IO 工具 |
| XZ for Java | 1.10 | Public Domain | xz 解压 |
| junrar | 7.5.5 | UnRAR License | RAR4 解压 |
| zip4j | 2.11.5 | Apache-2.0 | 加密 ZIP（AES-256 / ZipCrypto）、包内增删 |
| me.zhanghai.android.libarchive | 1.1.7 | Apache-2.0 | libarchive 的 JNI 封装 |
| libarchive（原生） | 随上述绑定 1.1.7 分发 | BSD-2-Clause | 7z / rar5 / tar.zst / lz4 / cab / iso / wim 等格式的核心引擎 |
| 7-Zip（7zz 25.01） | 25.01，交叉编译为 `jniLibs/{arm64-v8a,armeabi-v7a}/lib7zz.so` | LGPL-2.1-or-later（含 unRAR 限制），部分文件 BSD-3-Clause | 终端里的 7z 压缩 / 解压可执行文件 |

### 2.4 安装、签名与权限

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| Ackpine | 0.9.4 | Apache-2.0 | PackageInstaller 会话封装（12.1.1 起安装主链路改为本项目自建会话，本依赖仅保留） |
| apksig | 8.5.2 | Apache-2.0 | APK v1 / v2 / v3 签名与校验 |
| AndroidX DocumentFile | 1.0.1 | Apache-2.0 | SAF 文档树封装 |
| Shizuku API / Provider | 13.1.5 | Apache-2.0 | 借 shell（uid 2000）身份读受限目录 |

### 2.5 网络位置（SMB / SFTP / WebDAV）

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| SMBJ | 0.13.0 | Apache-2.0 | SMB2/3 客户端 |
| sshj | 0.38.0 | Apache-2.0 | SFTP 客户端 |
| Okio | 3.9.1 | Apache-2.0 | 书签文件与缓冲 IO |
| Ktor Client（CIO） | 3.5.1 | Apache-2.0 | WebDAV 的 HTTP 栈 |
| Ktor Client（Auth） | 3.5.1 | Apache-2.0 | WebDAV 认证 |
| BouncyCastle（bcprov-jdk18on） | 1.78.1 | Bouncy Castle License（MIT 风格） | sshj 的 Ed25519 / curve25519、SMB 认证 |
| dav4jvm | 3.0.2 | MPL-2.0 | WebDAV 协议实现 |

### 2.6 媒体、图像与文档

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| AndroidX Media3 ExoPlayer | 1.4.1 | Apache-2.0 | 内置音视频播放 |
| AndroidX Media3 UI | 1.4.1 | Apache-2.0 | 播放控件 |
| PdfiumAndroid（io.legere 分支） | 1.0.32 | Apache-2.0 | PDF 渲染绑定 |
| PDFium（原生） | 随 PdfiumAndroid 1.0.32 分发 | BSD-3-Clause | PDF 光栅化 |
| androidx.exifinterface | 1.3.7 | Apache-2.0 | 标准 EXIF 字段 |
| metadata-extractor | 2.19.0 | Apache-2.0 | 图片与媒体容器的扩展元数据 |

### 2.7 代码、DEX 与脚本

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| TreeSitter Java 绑定 | 0.26.6 | MIT | 语法树解析（代码结构视图） |
| tree-sitter-java | 0.23.5 | MIT | Java 语法 |
| tree-sitter-python | 0.25.0 | MIT | Python 语法 |
| tree-sitter-kotlin | 0.3.8.1 | MIT | Kotlin 语法 |
| tree-sitter-json | 0.24.8 | MIT | JSON 语法 |
| QuickJS Android | 0.9.2 | MIT | Ultraf 脚本插件引擎（只带 arm64-v8a / armeabi-v7a） |
| QuickJS（原生） | 随上述绑定分发 | MIT | 脚本引擎本体 |
| dexlib2 | 2.5.2 | BSD-3-Clause | DEX 读写、差异导出 |
| baksmali | 2.5.2 | BSD-3-Clause | DEX → smali 反汇编 |

### 2.8 凭据与加密

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| LazySodium Android | 5.1.0 | MPL-2.0 | libsodium 的 JNI 绑定 |
| libsodium（原生） | 随上述绑定分发 | ISC | XSalsa20-Poly1305，凭据保险箱 |
| JNA | 5.14.0 | Apache-2.0 / LGPL-2.1 双许可 | LazySodium 的本地调用 |

### 2.9 其他格式解析

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| ktoml-core-jvm | 0.7.1 | Apache-2.0 | Minecraft 模组的 TOML 解析 |

3D 预览不包含任何第三方渲染引擎：glTF / GLB 的解析与光栅化在 `core/model3d/` 中自实现。

### 2.10 仅测试使用

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| JUnit | 4.13.2 | EPL-1.0 | 单元测试 |
| org.json | 20240303 | JSON License | 单测中模拟 Android 的 `org.json` |

二者不进入发布 APK。

### 2.11 可选运行包（不随 APK 分发）

| 组件 | 版本 | 许可 | 说明 |
| --- | --- | --- | --- |
| CPython | 3.11.9（arm64-v8a） | PSF-2.0 | 用户在「终端 → 组件」中显式下载后才安装，主 APK 不含其任何字节 |
| OpenSSL | CPython 构建时静态链入 | Apache-2.0 | 同上，随运行包分发 |
| zlib / bzip2 / liblzma / libffi | 随 CPython 构建链入 | zlib / BSD 风格 / Public Domain / MIT | 同上 |
| pip / setuptools | 随 CPython 引导安装 | MIT | 安装 Python 模块 |

该运行包校验大小与 SHA-256 后才解压启用，不上传到任何第三方服务，也不随主 APK 或本项目的发布物打包分发。

终端里还可以安装 Termux 源里的包（python、nodejs、openjdk、git、curl、jq、jadx、apktool、openssh、vim）。这些由用户自行安装，本项目不分发、不打包，各自许可以 Termux 仓库为准。

## 三、图标与素材

| 素材 | 许可 | 说明 |
| --- | --- | --- |
| file-icon-vectors 1.0.0（vivid 系列：zip / 7z / rar / tar / gz / tgz / bz2 / xz / iso / cab / jar / war / xpi / deb / rpm） | MIT | 已转为 VectorDrawable，位于 `app/src/main/res/drawable/filetype_*.xml`，图形未改动 |
| Iconify 各图标集（文件类型、文件夹、操作图标） | 随图标集为 CC0 1.0 或 MIT | 逐集保留原许可，未改动图形 |
| zst / lz4 / lz / lzh / lha / wim 图标 | 本项目自绘 | `ui/ArchiveGlyph.kt`，视觉语言与上述素材一致 |

## 四、构建工具链（开源，不随产物分发）

| 工具 | 版本 | 许可 |
| --- | --- | --- |
| Gradle | 8.13 | Apache-2.0 |
| Android Gradle Plugin | 8.13.2 | Apache-2.0 |
| Kotlin / Compose 编译器插件 / serialization 插件 | 2.2.10 | Apache-2.0 |
| Android NDK | 28.2.13676358 | Apache-2.0（含 LLVM 各组件许可） |
| CMake | 3.22.1 | BSD-3-Clause |
| Android build-tools（d8 / aapt2 / apksigner / zipalign） | 37.0.0 | Apache-2.0 |
| JDK | 17 | GPL-2.0 with Classpath Exception |

## 五、本项目自研、不算第三方

- `fluent-ui/`（`compose-fluent-ui` 模块）：按钮、对话框、主题、动效，只依赖 Compose 与 Haze，代码属本项目。
- 3D 预览：glTF / GLB 解析与光栅化。
- 压缩加密实现、插件框架与加载器（Yesterday / Ftjao）、插件开发指南阅读器、Web 版界面与 HTTP 服务。
- 图标中标注「本项目自绘」的部分。

## 六、许可注意事项

1. **junrar（UnRAR License）**：允许随应用分发与使用，但禁止用其源码开发 RAR 压缩器。本项目只用它解压 RAR4。
2. **Shizuku（Apache-2.0）**：上游在 Apache-2.0 第 6 条基础上保留名称与图标权利。本项目仅依赖其 API 与 Provider，不使用 Shizuku 的名称、图标或 `moe.shizuku.privileged.api` 包名。
3. **dav4jvm、LazySodium（MPL-2.0）**：MPL 是文件级弱 copyleft。本项目以未修改的二进制依赖使用，未改动其源文件；如需修改，修改后的文件需以 MPL-2.0 公开。
4. **desugar_jdk_libs（GPL-2.0 with Classpath Exception）**：Classpath 例外允许与其它许可的代码链接，本项目按该例外使用。
5. **BouncyCastle**：使用其自有的 MIT 风格许可，保留版权与许可声明即可。
6. **PDFium / libarchive / libsodium / QuickJS**：均为宽松许可，分发时保留版权声明与许可文本。
7. **7-Zip（LGPL-2.1-or-later + unRAR 限制）**：本项目以独立的可执行文件（`lib7zz.so`）通过进程调用，未与项目代码静态链接，也未修改 7-Zip 源码——只新增了 Android 构建脚本（`CPP/7zip/var_android_arm64.mak`、`var_android_arm.mak`、`cmpl_android_arm64.mak`、`cmpl_android_arm.mak`）。源码可从 7-zip.org 获取，重新编译即可替换该可执行文件；如需修改 7-Zip 源码，修改部分需按 LGPL 公开。unRAR 限制条款适用于其 RAR 解压代码：不得用该代码开发 RAR 压缩器，本项目只用它解压。
8. **CPython 运行包（PSF-2.0）**：不随 APK 分发，由用户主动下载。若你要再分发该运行包，需一并提供 PSF 许可文本，并保留其中 OpenSSL / zlib / bzip2 / liblzma / libffi 各自的版权与许可声明。
9. **Gradle / AGP / Kotlin / NDK 等工具链**：只在构建期使用，不进入 APK；再分发产物时无需附带其许可文本，但你若分发构建环境本身则需遵守各自许可。

若你是分发者，请随 APK 一并提供本文件与 `LICENSE`；如需各上游完整许可原文，可在对应仓库的 `LICENSE` 文件中获取。

## 七、维护规则

1. 新增任何第三方依赖（含仅在测试或工具链中用到的），必须在同一提交里在本文件登记：组件名、版本（与 `build.gradle.kts` 完全一致）、许可、用途。
2. 升级版本时同步改本文件的版本列，不要留旧版本号。
3. 新增原生二进制（`.so`）时，要写清它是源码编译还是随绑定分发，以及替换方式。
4. 许可与本文件冲突时以各上游 `LICENSE` 原文为准，并在本文件「许可注意事项」里记录冲突点与处理方式。
5. 发布前核对：`unzip -l app-release.apk | grep -i license` 能看到随包携带的许可文本，`META-INF` 里不应缺失主要依赖的 LICENSE。