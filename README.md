# File Explorer

[English](README.en.md) · 简体中文

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84.svg)](#兼容性)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF.svg)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-1.9-4285F4.svg)](https://developer.android.com/jetpack/compose)

面向 Android 的桌面级文件管理器。以 Windows 资源管理器的交互模型为参照，提供多标签浏览、全格式归档处理、APK 工具链、网络位置、内置终端与可扩展插件运行时。全部解析与渲染在本机完成，不依赖账号或云服务。

```
功能 · 架构 · 兼容性 · 构建 · 文档 · 限制 · 贡献 · 许可
```

## 概述

Android 自带的文件选择器解决的是"挑一个文件"，而不是"管理一批文件"。File Explorer 补齐的是后者：地址栏面包屑、前进后退、多标签、右键菜单、框选、列头排序、属性面板，以及在这些基础交互之上的一整套文件处理能力。

文件来源被抽象为统一的 `FileEntry`：本地路径、SAF `content://`、Shizuku / root 通道共用同一套接口。界面与操作逻辑不因来源分叉，因此 U 盘、受限目录与普通内部存储的行为保持一致。

### 设计原则

1. **显式能力。** 不可用的操作不出现在界面，或明确标注只读、不支持；不放置点击后无响应的入口。
2. **统一抽象。** 所有文件操作面向同一套接口，权限与来源差异收敛在数据层。
3. **本机优先。** 压缩、解析、渲染、传输均在本机完成；网络只用于用户显式配置的远端位置与局域网传输。

## 功能

### 浏览与管理

- 多标签页，每个标签独立维护路径、历史与选择状态；地址栏面包屑、前进 / 后退 / 向上 / 刷新。
- 详细信息、大图标、列表三种视图，列头排序，图片与视频缩略图带 LRU 缓存。
- 右键菜单与 Windows 同构（文件 / 空白两套），支持触屏长按与鼠标右键；「打开方式」列出全部已注册应用及真实图标。
- 新建、重命名、批量重命名（查找替换 / 前后缀 / 序号）、属性面板（递归大小、权限、时间、MD5 / SHA-256）、隐藏文件开关、收藏与最近访问。
- 删除进入回收站，支持单项还原与整体清空；文件夹可固定到侧边栏。
- 文本与代码编辑器：多语言语法高亮、多编码、浮动查找替换、代码结构面板。

### 归档与加密

- 覆盖 ZIP、7Z、RAR / RAR5、TAR 及各压缩流、CAB、ISO、LZH、CPIO、XAR 等格式；复合后缀按真实容器命名。
- 归档即目录：分层浏览、面包屑导航、目录优先排序；ZIP 系容器支持包内添加与删除条目。
- ZIP AES-256 加密按 WinZip AE-2 规范写出，写入后做双重校验（JDK 无法直接读取、标准实现可解密），因此第三方归档工具输入密码即可解开。
- 解压前探测加密状态并索取密码；逐条校验 CRC32 与声明长度，损坏成员跳过并报出条目名。

### 安装与逆向

- `.apk`、`.apks`、`.apkm`、`.xapk` 经系统 `PackageInstaller` 会话安装；套装解包后逐条校验长度，并在创建会话前验证 base APK 可解析。
- ARSC、AXML、DEX（035–041）、十六进制解析；DEX 字符串等长替换、差异 dex 导出、smali 反汇编。
- SQLite 编辑器支持表浏览、单元格编辑、插入删除行与原始 SQL。
- zipalign、去签名重打包、apksig v1/v2/v3 签名与证书校验；五步改包面板与 apktool 工程导出。

### 预览与播放

- 图片查看器（EXIF 校正）、矢量图预览、PDF 阅读器（Pdfium，支持密码文档）、元数据面板。
- 内置音视频播放器：进度拖动、六档倍速、静音；音频支持 ±15 秒跳转。
- 3D 模型预览为自研实现：纯 Kotlin 解析 glTF / GLB，软件光栅化后经系统画布绘制，不引入第三方渲染引擎，也不依赖 GPU 驱动。

### 连接与自动化

- 网络位置：SMB2/3、SFTP、WebDAV 书签，浏览与下载；凭据经 libsodium 密封，主密钥由 Android Keystore 包裹。
- 外部控制：MCP over HTTP（Bearer 令牌、默认回环）、Shizuku 用户服务、ADB 转发与广播通道。
- 局域网收发：LocalSend v2 兼容的发现、接收与发送。
- 系统集成：作为文件选择器响应 `GET_CONTENT` / `OPEN_DOCUMENT`；注册 `ACTION_VIEW` 并在打开后定位到文件所在目录；OTG / SD 卡挂载枚举与安全弹出；已安装应用管理与分片 APK 提取。

### 扩展

- 插件为自定义容器（`.fep` / `.nfep`），不是 APK；Yesterday 加载器承载轻量插件，Ftjao 加载器承载需要高危能力的插件，`runtime = ultraf` 时由 QuickJS 执行脚本。
- 插件仅能访问主包导出的 `FEPlugin` / `FEPluginContext`；能力按白名单校验，异常按加载器隔离。

## 架构

| 层 | 模块 | 职责 |
| --- | --- | --- |
| 界面 | `ui/`、`compose-fluent-ui/` | 标签页、菜单、面板、播放器、逆向页；Fluent 2 控件与 Mica / Acrylic 材质 |
| 领域 | `core/` | 文件操作、归档与加密、回收站、安装器、网络位置、模型解析、插件运行时 |
| 解析 | `core/rev/`、`core/model3d/`、`core/mc/` | DEX / ARSC / AXML 改写、glTF 解析与光栅化、模组图标识别 |
| 平台 | `core/` 外部通道 | MCP 服务、Shizuku 用户服务、ADB 通道、SAF 授权 |
| 原生 | `src/main/cpp/` | libarchive 绑定、PTY（ptmx/pts + fork + setsid） |

长任务统一走协程与 `BusyState`：进度、阶段文案与取消信号集中上报，文件操作不占用主线程。文件来源差异由 `FileEntry` 收敛，权限失败在操作层转换为可读提示，而不是抛出底层异常。

## 兼容性

| 项目 | 要求 |
| --- | --- |
| 系统版本 | Android 8.0（API 26）及以上 |
| 编译 | compileSdk 37 / targetSdk 36 |
| ABI | arm64-v8a、armeabi-v7a |
| 构建环境 | JDK 17、Gradle 8.13、AGP 8.13.2 |
| 运行时权限 | Android 11+ 需「所有文件访问权限」；Shizuku、ADB 为可选项 |

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk

./gradlew :app:assembleRelease     # 产物：app/build/outputs/apk/release/app-release.apk
./gradlew :app:compileReleaseKotlin # 仅编译检查
./gradlew :app:testDebugUnitTest    # 单元测试
```

仓库内 `keystore/fluentexplorer.jks`（alias `explorer`，口令 `explorer11`）用于本地签名。发布证书 SHA-256：`0a066897208ae89a9195e274ade2c77175571ccd3704a5d4660152866a109063`。

首次启动授予文件访问权限；未授权时仅能浏览应用私有目录。

## 目录结构

```
app/
  src/main/java/com/explorer/apk/
    core/            文件操作、归档、安装、回收站、网络位置、插件
    core/rev/        DEX / ARSC / AXML 解析与改写
    core/model3d/    glTF 解析、OBJ/STL 转换、GLB 写出
    core/mc/         Minecraft 模组图标识别
    core/term/       终端会话与组件安装
    ui/              标签页、菜单、面板、播放器、逆向页、选择器
  src/main/aidl/     Shizuku 用户服务接口
  src/main/cpp/      PTY 与 libarchive 原生层
compose-fluent-ui/   Fluent 主题、控件、菜单、材质
docs/                插件开发指南
samples/             插件示例
keystore/            发布签名
```

## 文档

| 文档 | 内容 |
| --- | --- |
| [`docs/plugin-dev-guide.txt`](docs/plugin-dev-guide.txt) | 插件格式、清单字段、接口、编译打包、排错、脚本子模式 |
| [`CHANGELOG.md`](CHANGELOG.md) | 逐版本变更与原因 |
| [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) | 第三方组件与素材许可 |

## 已知限制

| 领域 | 限制 |
| --- | --- |
| 归档 | 仅 ZIP 支持加密；7z 加密包无法解；仅 ZIP 系容器可在包内增删 |
| 3D | 仅几何与单色光照，无贴图与动画；深度使用画家算法，不保证逐像素正确；超大模型抽样显示 |
| 安装 | xapk 内的 obb 不自动安装；aab / ipa 仅作归档浏览 |
| 网络位置 | 仅浏览与下载，不提供上传、远端改名、在线预览 |
| 逆向 | ARSC / AXML 不支持二进制原地写回；jadx、apktool 需在 Termux 中自行安装 |
| 权限 | Shizuku 提供 shell（uid 2000）而非 root；安全弹出缺少公开 API，部分机型需跳转系统设置 |
| 平台 | TIFF / JPEG XL / SVG 无系统解码器；Android 11 以下无系统级模糊 |

每条限制的成因与替代方案在文档相应章节中说明。

## 贡献

- 提交 Issue 时请附设备型号、系统版本、复现步骤与日志；涉及文件的问题请说明文件格式与来源。
- 提交 PR 请保持单一职责，新增能力需同步补充边界说明与失败路径；不接受仅为压缩体积而移除既有能力的改动。
- 新增依赖须可分发、许可兼容 MIT，并在 `THIRD-PARTY-NOTICES.md` 中登记。

## 许可

主体以 [MIT](LICENSE) 协议开源。第三方组件与图标素材的许可见 [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md)。插件与主包许可相互独立，插件作者自行承担其代码的责任。

> 仅允许对自己拥有、已获得授权的应用进行反编译与修改；不得用于破解他人付费应用或绕过安全机制。