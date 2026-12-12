# File Explorer

English · [简体中文](README.md)

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84.svg)](#compatibility)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF.svg)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-1.9-4285F4.svg)](https://developer.android.com/jetpack/compose)

A desktop-class file manager for Android. It follows the interaction model of Windows File Explorer and adds archive tooling, an APK toolchain, network locations, a built-in terminal and a plugin runtime. All parsing and rendering happen on-device; no account or cloud service is involved.

## Overview

Android's document picker answers "choose a file", not "manage a set of files". File Explorer targets the latter: breadcrumb navigation, multi-tab browsing, context menus, marquee selection, column sorting, property sheets and a full set of file operations on top of them.

Every file source is normalised into a single `FileEntry`: local paths, SAF `content://` URIs and Shizuku / root channels share one interface, so removable storage, restricted directories and internal storage behave identically.

### Design principles

1. **Explicit capability.** Unsupported operations are absent from the UI or marked read-only; no dead buttons.
2. **Unified abstraction.** Source and permission differences are confined to the data layer.
3. **Local first.** Archiving, parsing, rendering and transfers run on-device; networking is limited to user-configured remote locations and LAN transfer.

## Features

### Browsing and management

- Multi-tab browsing with independent paths, history and selection; breadcrumb address bar and forward / back / up navigation.
- Details, large-icon and list views with sortable columns and cached thumbnails.
- Windows-style context menus (files and empty space), mouse and touch support; "Open with" lists installed apps with real icons.
- Create, rename, batch rename, property sheet (recursive size, permissions, timestamps, MD5 / SHA-256), hidden files, favourites and recent items.
- Deletion moves items to a recycle bin with restore and empty actions; folders can be pinned to the sidebar.
- Text and code editor with syntax highlighting, multiple encodings, find-and-replace and an outline panel.

### Archives and encryption

- ZIP, 7Z, RAR / RAR5, TAR and compressed streams, CAB, ISO, LZH, CPIO, XAR and more; compound suffixes are named after the real container.
- Archives behave like folders: hierarchical browsing, and content editing inside ZIP-family containers.
- ZIP AES-256 encryption follows the WinZip AE-2 specification and is verified after writing, so third-party tools can open the archive with the same password.
- Password prompting happens before extraction; CRC32 and declared lengths are validated per entry, broken members are reported by name.

### Installation and reverse engineering

- `.apk`, `.apks`, `.apkm` and `.xapk` install through `PackageInstaller` sessions; bundles are unpacked and length-checked, and the base APK is validated before a session is created.
- ARSC, AXML, DEX (035–041) and hex inspection; equal-length DEX string replacement, diff dex export, smali disassembly.
- SQLite editor with table browsing, cell editing, row insertion/deletion and raw SQL.
- zipalign, re-packaging, apksig v1/v2/v3 signing and certificate verification; five-step repack panel and apktool project export.

### Preview and playback

- Image viewer with EXIF orientation, vector drawable preview, PDF reader (Pdfium, password-protected documents supported), metadata panel.
- Built-in media player: seek by dragging, six playback speeds, mute; ±15 second jumps for audio.
- 3D preview is implemented in-house: glTF / GLB parsing in Kotlin, software rasterisation, drawn through the system canvas — no third-party engine and no GPU driver dependency.

### Connectivity and automation

- Network locations: SMB2/3, SFTP and WebDAV bookmarks for browsing and download; credentials sealed with libsodium and wrapped by a Keystore key.
- External control: MCP over HTTP with bearer tokens (loopback by default), Shizuku user service, ADB forwarding and broadcast channel.
- LocalSend v2 compatible discovery, receive and send.
- System integration: file picker for `GET_CONTENT` / `OPEN_DOCUMENT`, `ACTION_VIEW` handler that reveals the file in its directory, OTG / SD card enumeration and safe eject, installed-app management with split APK extraction.

### Extensibility

- Plugins use a custom container (`.fep` / `.nfep`), not APK; the Yesterday loader hosts lightweight plugins, Ftjao hosts plugins that need elevated capabilities, and `runtime = ultraf` executes JavaScript through QuickJS.
- Plugins can only reach the exported `FEPlugin` / `FEPluginContext`; capabilities are allow-listed and failures are isolated per loader.

## Architecture

| Layer | Module | Responsibility |
| --- | --- | --- |
| UI | `ui/`, `compose-fluent-ui/` | Tabs, menus, panels, player, reverse-engineering screens; Fluent 2 controls and Mica / Acrylic materials |
| Domain | `core/` | File operations, archives and encryption, recycle bin, installer, network locations, model parsing, plugin runtime |
| Parsers | `core/rev/`, `core/model3d/`, `core/mc/` | DEX / ARSC / AXML rewriting, glTF parsing and rasterisation, mod icon detection |
| Platform | channels in `core/` | MCP server, Shizuku user service, ADB channel, SAF grants |
| Native | `src/main/cpp/` | libarchive binding, PTY (ptmx/pts + fork + setsid) |

Long-running work is dispatched through coroutines and reported via `BusyState`, which carries stage text, progress and cancellation.

## Compatibility

| Item | Requirement |
| --- | --- |
| OS | Android 8.0 (API 26) or later |
| SDK | compileSdk 37 / targetSdk 36 |
| ABI | arm64-v8a, armeabi-v7a |
| Toolchain | JDK 17, Gradle 8.13, AGP 8.13.2 |
| Permissions | All-files access on Android 11+; Shizuku and ADB are optional |

## Building

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk

./gradlew :app:assembleRelease      # output: app/build/outputs/apk/release/app-release.apk
./gradlew :app:compileReleaseKotlin # compile check only
./gradlew :app:testDebugUnitTest    # unit tests
```

A local signing keystore is included at `keystore/fluentexplorer.jks` (alias `explorer`, password `explorer11`). Release certificate SHA-256: `0a066897208ae89a9195e274ade2c77175571ccd3704a5d4660152866a109063`.

## Documentation

| Document | Content |
| --- | --- |
| [`docs/plugin-dev-guide.txt`](docs/plugin-dev-guide.txt) | Plugin format, manifest fields, APIs, build pipeline, troubleshooting, script mode |
| [`CHANGELOG.md`](CHANGELOG.md) | Per-release changes and rationale |
| [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) | Third-party licences |

## Known limitations

| Area | Limitation |
| --- | --- |
| Archives | Encryption is ZIP-only; 7z encrypted archives cannot be opened; in-archive editing is limited to ZIP-family containers |
| 3D | Geometry with flat shading only; painter's algorithm instead of a depth buffer; very large meshes are sampled |
| Installation | OBB files inside xapk are not installed; aab / ipa are browsable only |
| Network | Browse and download only; no upload, remote rename or online preview |
| Reverse engineering | No binary write-back for ARSC / AXML; jadx and apktool must be installed in Termux |
| Privileges | Shizuku grants shell (uid 2000), not root; safe eject falls back to system settings on some devices |
| Platform | No system decoder for TIFF / JPEG XL / SVG; no system blur below Android 11 |

## Contributing

- Issues should include device model, OS version, reproduction steps and logs.
- Pull requests should stay focused; new capabilities must document their failure paths and boundaries.
- New dependencies must be redistributable, MIT-compatible and registered in `THIRD-PARTY-NOTICES.md`.

## License

Released under the [MIT](LICENSE) licence. Third-party components and assets are covered by their respective licences in [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

> Reverse engineering is permitted only for applications you own or are authorised to inspect.