# File Explorer — Windows 11 文件资源管理器（Android 复刻）

包名：`com.explorer.apk`（原版进程名 `explorer.exe` → 加 `com.` 前缀、`.exe` 换成 `.apk`）
最低系统：Android 9（minSdk 26，Android 8.0 亦可安装）
技术栈：Jetpack Compose + **compose-fluent-ui**（内置 Fluent 2 控件层 + Mica/Acrylic 材质模拟）+ **Haze**（真实高斯模糊，Android 12+ 生效，低版本自动降级为透底材质）

## 构建

```bash
export JAVA_HOME=/path/to/jdk17
./gradlew :app:assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

仓库内已包含签名用 keystore（`keystore/fluentexplorer.jks`，口令 `explorer11`），可直接安装。

## 屏幕适配

- 强制横屏（`sensorLandscape`），按 16:9 手机为主设计，平板自动加宽导航窗格（208 / 232 / 260dp 三档）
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
| 右键菜单（文件 / 空白处两套，与 Windows 同结构） | ✅ 触屏长按 / 鼠标右键，多级子菜单 |
| “打开方式”列出全部已注册应用 | ✅ 二级菜单直接列出应用名 + 真实图标，点谁用谁，附带“选择其他应用…” |
| 文件类型图标 | ✅ Office / PDF / 压缩包 / 文本 / 图片 / 音频 / 视频使用真实图标，其余为手绘 Win11 风格字形 |
| APK 图标 | ✅ 可解析的安装包直接取包内应用图标；损坏/加密包回退到 Android 默认图标 |
| 新建文件夹、文本文档、Word、PowerPoint、Excel、ZIP | ✅ Office 模板为真实 OOXML，可直接被 Office 打开 |
| 解压 ZIP / 7Z / RAR / TAR / GZ / BZ2 / XZ | ✅ 支持浏览压缩包、单条目预览、解压全部 |
| 压缩为 ZIP / 7Z / TAR.GZ | ✅ |
| 属性（大小、位置、时间、权限、MD5/SHA-256） | ✅ 目录大小递归统计 |
| 浅色 / 深色跟随系统 | ✅ 含手动覆盖（设置） |

## MT 管理器式能力

- 多标签 + 历史记录 + 最近访问
- 批量选择、批量重命名（查找替换 / 前后缀 / 序号）
- 压缩包内浏览与单项提取
- APK 信息面板（包名、版本、SDK、权限列表、直接安装）
- 文本 / 代码编辑器（等宽字体、换行开关、UTF-8 保存）
- 隐藏文件开关、MD5 / SHA-256 校验

## 已知限制

- 未实现 root 提权（普通应用权限模型下无法写入 `/data` 等系统分区）
- 未实现双窗格与 FTP/SMB 客户端
- Android 11 以下没有系统级模糊，Mica 使用固定透底 + 渐变噪声近似

## 目录结构

```
app/                    应用模块（UI、文件操作、压缩、编辑器）
fluent-ui/              compose-fluent-ui：Fluent 主题、控件、菜单、Mica/Acrylic
keystore/               发布签名
```