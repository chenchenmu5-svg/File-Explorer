# 第三方组件与素材许可

本项目主体以 MIT 协议发布（见 `LICENSE`）。下列第三方内容各自保留原许可，均以未修改的二进制形式随 APK 分发，源码可在各自上游仓库获取。

分发时需遵守的额外条款集中列在文末「许可注意事项」。

## 运行时库

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| AndroidX Core KTX | 1.15.0 | Apache-2.0 | 基础框架 |
| AndroidX Activity Compose | 1.10.1 | Apache-2.0 | Activity 与 Compose 集成 |
| AndroidX Lifecycle Runtime Compose | 2.9.0 | Apache-2.0 | 生命周期感知 |
| AndroidX DocumentFile | 1.0.1 | Apache-2.0 | SAF 文档树封装 |
| Jetpack Compose（UI / Foundation / Material3） | 1.9.0 | Apache-2.0 | 全部界面 |
| Material Icons Extended | 1.7.8 | Apache-2.0 | 图标 |
| Kotlin Standard Library / Coroutines | 2.2.10 / 1.9.0 | Apache-2.0 | 语言运行时与异步 |
| Haze | 1.6.10 | Apache-2.0 | Android 12+ 背景模糊 |
| Apache Commons Compress | 1.28.0 | Apache-2.0 | zip / tar 读写 |
| Apache Commons IO | 2.20.0 | Apache-2.0 | IO 工具 |
| XZ for Java | 1.10 | Public Domain | xz 解压 |
| junrar | 7.5.5 | UnRAR License | RAR4 解压 |
| zip4j | 2.11.5 | Apache-2.0 | 加密 ZIP 读取、包内增删 |
| Ackpine | 0.9.4 | Apache-2.0 | PackageInstaller 会话封装（12.1.1 起安装主链路改为本项目自建 PackageInstaller，本依赖仅保留） |
| apksig | 8.5.2 | Apache-2.0 | APK 签名与校验 |
| Shizuku API / Provider | 13.1.5 | Apache-2.0 | shell 身份访问受限目录 |
| PdfiumAndroid（io.legere 分支） | 1.0.32 | Apache-2.0 | PDF 渲染绑定 |
| androidx.exifinterface | 1.3.7 | Apache-2.0 | 标准 EXIF 字段 |
| metadata-extractor | 2.19.0 | Apache-2.0 | 图片与媒体容器元数据 |
| TreeSitter Java 绑定 | 0.26.6 | MIT | 代码结构解析 |
| TreeSitter Java / Python / Kotlin / JSON 语法 | 0.23.5 / 0.25.0 / 0.3.8.1 / 0.24.8 | MIT | 同上 |
| QuickJS Android | 0.9.2 | MIT | Ultraf 脚本插件引擎 |
| SMBJ | 0.13.0 | Apache-2.0 | SMB2/3 客户端 |
| sshj | 0.38.0 | Apache-2.0 | SFTP 客户端 |
| Okio | 3.9.1 | Apache-2.0 | 书签文件读写 |
| Ktor Client（CIO / Auth） | 3.5.1 | Apache-2.0 | WebDAV 的 HTTP 栈 |
| BouncyCastle（bcprov-jdk18on） | 1.78.1 | Bouncy Castle License（MIT 风格） | sshj 算法与 SMB 认证 |
| dav4jvm | 3.0.2 | MPL-2.0 | WebDAV 协议 |
| LazySodium Android | 5.1.0 | MPL-2.0 | libsodium 的 JNI 绑定 |
| JNA | 5.14.0 | Apache-2.0 / LGPL-2.1 双许可 | LazySodium 的本地调用 |
| AndroidX Media3（ExoPlayer / UI） | 1.4.1 | Apache-2.0 | 内置音视频播放 |
| kotlinx-serialization-json | 1.9.0 | Apache-2.0 | 模组 JSON 解析 |
| ktoml-core-jvm | 0.7.1 | Apache-2.0 | 模组 TOML 解析 |
| Coil（coil-base） | 2.7.0 | Apache-2.0 | 模组图标解码 |
| dexlib2 | 2.5.2 | BSD-3-Clause | 差异 dex 导出 |
| baksmali | 2.5.2 | BSD-3-Clause | smali 反汇编 |
| desugar_jdk_libs | 2.1.5 | GPL-2.0 with Classpath Exception | Java 8+ API 兼容（minSdk 26） |

## 原生组件

| 组件 | 版本 | 许可 | 说明 |
| --- | --- | --- | --- |
| libarchive | 随 zhanghai/libarchive 1.1.7 分发 | BSD-2-Clause | 7z / rar5 / tar.* / zst / lz4 等格式 |
| libarchive Android 绑定（me.zhanghai.android.libarchive） | 1.1.7 | Apache-2.0 | JNI 封装 |
| PDFium | 随 PdfiumAndroid 1.0.32 分发 | BSD-3-Clause | PDF 光栅化 |
| libsodium | 随 LazySodium 5.1.0 分发 | ISC | XSalsa20-Poly1305 凭据加密 |
| QuickJS | 随 quickjs-android 0.9.2 分发 | MIT | 脚本引擎 |
| 7-Zip（7zz，25.01） | 由 25.01 源码交叉编译，产物 `jniLibs/{arm64-v8a,armeabi-v7a}/lib7zz.so` | LGPL-2.1-or-later（含 unRAR 限制），部分文件 BSD-3-Clause | 7-Zip 终端引擎的压缩 / 解压可执行文件 |

3D 预览不包含任何第三方渲染引擎：glTF / GLB 解析与光栅化在 `core/model3d/` 中自实现。

## 可选运行包（不随 APK 分发）

| 组件 | 版本 | 许可 | 说明 |
| --- | --- | --- | --- |
| CPython | 3.11.9（arm64-v8a） | PSF-2.0 | 用户主动下载后才安装的 Python 运行环境，主 APK 不含其任何字节 |
| OpenSSL | CPython 构建时静态链入 | Apache-2.0 | 同上，随运行包分发 |
| zlib / bzip2 / liblzma / libffi | 随 CPython 构建链入 | zlib / BSD 风格 / Public Domain / MIT | 同上 |
| pip / setuptools | 随 CPython 引导安装 | MIT | 同上，用于安装 Python 模块 |

该运行包由用户在「终端 → 组件」中显式下载，校验大小与 SHA-256 后才解压启用；不上传到任何第三方服务，也不随主 APK 或本项目的发布物打包分发。

---

## 图标与素材

| 素材 | 许可 | 说明 |
| --- | --- | --- |
| file-icon-vectors 1.0.0（vivid 系列：zip / 7z / rar / tar / gz / tgz / bz2 / xz / iso / cab / jar / war / xpi / deb / rpm） | MIT | 已转为 VectorDrawable，位于 `app/src/main/res/drawable/filetype_*.xml`，图形未改动 |
| Iconify 各图标集（文件类型、文件夹、操作图标） | 随图标集为 CC0 1.0 或 MIT | 逐集保留原许可，未改动图形 |
| zst / lz4 / lz / lzh / lha / wim 图标 | 本项目自绘 | `ui/ArchiveGlyph.kt`，视觉语言与上述素材一致 |

## 仅测试使用

| 组件 | 版本 | 许可 | 用途 |
| --- | --- | --- | --- |
| JUnit | 4.13.2 | EPL-1.0 | 单元测试 |
| org.json | 20240303 | JSON License | 单元测试中模拟 Android 的 `org.json` |

二者不进入发布 APK。

## 许可注意事项

1. **junrar（UnRAR License）**：允许随应用分发与使用，但禁止用其源码开发 RAR 压缩器。本项目只用它解压 RAR4。
2. **Shizuku（Apache-2.0）**：上游在 Apache-2.0 第 6 条基础上保留名称与图标权利。本项目仅依赖其 API 与 Provider，不使用 Shizuku 的名称、图标或 `moe.shizuku.privileged.api` 包名。
3. **dav4jvm、LazySodium（MPL-2.0）**：MPL 是文件级弱 copyleft。本项目以未修改的二进制依赖使用，未改动其源文件；如需修改，修改后的文件需以 MPL-2.0 公开。
4. **desugar_jdk_libs（GPL-2.0 with Classpath Exception）**：Classpath 例外允许与闭源或其它许可的代码链接，本项目按该例外使用。
5. **BouncyCastle**：使用其自有的 MIT 风格许可，保留版权与许可声明即可。
6. **PDFium / libarchive / libsodium**：均为宽松许可，分发时保留版权声明与许可文本。
7. **7-Zip（LGPL-2.1-or-later + unRAR 限制）**：本项目以独立的可执行文件（`lib7zz.so`）通过进程调用，未与项目代码静态链接，也未修改 7-Zip 源码——只新增了 Android 构建脚本（`CPP/7zip/var_android_arm64.mak`、`var_android_arm.mak`、`cmpl_android_arm64.mak`、`cmpl_android_arm.mak`）。源码可从 7-zip.org 获取，重新编译即可替换该可执行文件；如需修改 7-Zip 源码，修改部分需按 LGPL 公开。unRAR 限制条款适用于其 RAR 解压代码：不得用该代码开发 RAR 压缩器，本项目只用它解压。
8. **CPython 运行包（PSF-2.0）**：不随 APK 分发，由用户主动下载。若你要再分发该运行包，需一并提供 PSF 许可文本，并保留其中 OpenSSL / zlib / bzip2 / liblzma / libffi 各自的版权与许可声明。

若你是分发者，请随 APK 一并提供本文件与 `LICENSE`；如需各上游完整许可原文，可在对应仓库的 `LICENSE` 文件中获取。