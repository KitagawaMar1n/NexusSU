# NexusSU — KernelSU 衍生版

NexusSU 是基于 [KernelSU](https://github.com/tiann/KernelSU) `v3.3.2` 的衍生版（fork）。
内核、ksud、模块与功能逻辑与官方 KernelSU 一致，但更换了品牌标识（应用名、包名）、签名密钥，并做了独立的界面视觉与图标重设计（六边形 Nexus「N」标志、深空渐变品牌卡、青色主题、悬浮胶囊底栏）。

## 与上游的差异

| 项目 | 上游 KernelSU v3.3.2 | NexusSU |
| --- | --- | --- |
| 应用名 | `KernelSU` | `NexusSU` |
| 包名（applicationId） | `me.weishu.kernelsu` | `marin.nexussu.manager` |
| 签名证书 | 官方发布密钥 | NexusSU 自签密钥（见下） |
| 内核模块默认管理器包名 | `me.weishu.kernelsu` | `marin.nexussu.manager` |
| 内核模块默认签名证书大小 | `0x033b` | `0x0330` |
| 内核模块默认签名证书 SHA-256 | `c37106…d2d6` | `aa21a2a180baee0e89aff34fb574b493e7518387084f59e34483a85e2afdc83c` |
| 功能 / 交互流程 / 模块机制 | 官方实现 | 完全一致（未改动任何功能逻辑） |
| 应用图标 / 启动页 | 官方双色块 K 标 | 重设计的六边形 Nexus「N」标（深空蓝底 + 青紫渐变六边形环 + 节点圆点） |
| 默认主题主色 | 跟随系统/壁纸 | Nexus 青 `#0D9488`（可在「配色」中改回跟随壁纸或任意颜色） |
| 默认底部导航 | 经典底部栏 | 悬浮胶囊底栏（`enableFloatingBottomBar` 默认开启，可在设置关闭） |
| 首页 | 官方状态卡 | 顶部新增深空渐变 Nexus 品牌卡（新 Logo、NexusSU 字标、「工作中」状态胶囊、标语、版本号），文案改为 NexusSU 品牌文案 |

内核/构建配置改动 3 处：

1. `manager/app/build.gradle.kts`：默认 `KSU_NAME` 改为 `NexusSU`，默认 `KSU_PACKAGE_NAME` 改为 `marin.nexussu.manager`（仍可用 `-PKSU_NAME=` / `-PKSU_PACKAGE_NAME=` 覆盖）。
2. `kernel/Kbuild`：`KSU_PACKAGE_NAME`、`KSU_EXPECTED_SIZE`、`KSU_EXPECTED_HASH` 默认值改为 NexusSU 的包名与签名证书指纹（仍可通过 make 参数覆盖）。
3. `userspace/ksud/build.rs`：`KSU_PACKAGE_NAME` 默认值改为 `marin.nexussu.manager`。

> 说明：Kotlin/Java 包命名空间（`me.weishu.kernelsu`）未重命名，它只是内部类路径，不体现在桌面图标与应用信息里，不影响与官方共存安装（共存取决于 applicationId）。

## 界面与图标改造（NexusSU 品牌）

- **应用图标（自适应图标，矢量）**：`ic_launcher_background.xml` 深空蓝渐变叠加青/紫柔光；`ic_launcher_foreground.xml` 青→靛→紫渐变六边形环（三顶点带节点圆点）+ 白→浅青「N」字；`ic_launcher_monochrome.xml` 单色版；`ic_nexus_logo.xml` 带圆角深空底的完整 Logo。
- **默认主题**：`SettingsRepositoryImpl` 中 `key_color` 默认 `0xFF0D9488`（Nexus 青）。
- **底部导航**：`enable_floating_bottom_bar` 默认 `true`（悬浮胶囊底栏）。
- **首页品牌卡**：`ui/component/NexusBrand.kt` 的 `NexusHeroCard`，插入 Miuix / Material 两种首页顶部。
- **关于页 / 模块页**：Logo 容器改用新的 `ic_nexus_logo`。
- **文案**：中英文文案中的「KernelSU 管理器」等表述统一改为 NexusSU。

## 版本号（已重置为 1.0.0）

| 组件 | 版本名 | 版本代码 |
| --- | --- | --- |
| 管理器 APK | `1.0.0` | `10000` |
| ksud（三架构） | `1.0.0` | `10000` |
| 内核模块 `kernelsu.ko` | 内核 `KSU_VERSION=10000` | — |

- `manager/build.gradle.kts`：`getVersionName()` 固定返回 `"1.0.0"`，`getVersionCode()` 固定返回 `10000`（APK 产物名 `NexusSU_1.0.0_10000-release.apk`）。
- `userspace/ksud/build.rs`：`VERSION_CODE=10000`、`VERSION_NAME=1.0.0`。
- `kernel/Kbuild`：`KSU_VERSION := 10000`。
- git tag `v3.3.2-nexus.1` 仅作为上游基线标记。
- 版本代码从 32768 变为 10000，旧版 NexusSU 需卸载后重新安装。
- **独立更新通道（只检查 NexusSU 自己的版本）**：
  - 新增 `ui/util/NexusUpdate.kt` 的 `checkNewVersion()` / `checkNewVersionResult()`，只读取 NexusSU 自有发布清单，不再访问 `tiann/KernelSU` 的 releases；`Downloader.kt` 中的上游检查已删除。
  - 清单地址由构建参数 `NEXUSSU_UPDATE_URL` 注入 `BuildConfig.NEXUSSU_UPDATE_URL`，默认指向 `https://raw.githubusercontent.com/KitagawaMar1n/NexusSU/main/update.json`。
  - 清单 JSON 格式：`{"versionCode":10001,"versionName":"1.0.1","downloadUrl":"https://.../NexusSU_v1.0.1_10001-release.apk","changelog":"..."}`；只有 `versionCode` 大于当前 `BuildConfig.VERSION_CODE`（10000）才会提示更新。
  - 设置页新增「立即检查更新」手动入口（Miuix / Material 均有）：无更新 Toast「当前已是最新版本 1.0.0」，有更新弹出对话框并可打开下载链接。

## 签名密钥

- Keystore：`~/keys/nexussu-release.jks`（JKS，RSA 2048，有效期 10000 天）
- Alias：`nexussu`，Store/Key 密码：`nexussu123456`
- 证书：`CN=NexusSU, OU=NexusSU, O=NexusSU, C=CN`
- 证书 DER 大小：816 字节（`0x0330`）
- 证书 DER SHA-256：`aa21a2a180baee0e89aff34fb574b493e7518387084f59e34483a85e2afdc83c`

## 内核模块

- 官方 KernelSU 内核模块不会把 NexusSU 管理器识别为管理器，必须使用 `kernel/` 以 NexusSU 参数重编的 LKM。
- 已为 aarch64 与 x86_64 各 8 个 GKI KMI 编出 `kernelsu.ko`（android12-5.10、13-5.10、13-5.15、14-5.15、14-6.1、15-6.6、16-6.12、17-6.18），内嵌进 ksud；riscv64 仅管理器内 ksud（无 LKM）。

## 构建管理器 APK

环境：JDK 21、Android SDK（platform `android-37.2`、build-tools `37.0.0`、NDK `30.0.16248370`、CMake `3.22.1`）、Gradle `9.9.3`。

```bash
cd manager
# 放入三个 ABI 的 libksud.so 与 key.jks，并在 gradle.properties 写入签名配置
gradle assembleRelease
# 产物：app/build/outputs/apk/release/NexusSU_<versionName>_<versionCode>-release.apk
```

版本号固定为 `1.0.0`（`versionCode = 10000`）。更新检查清单地址可用 `-PNEXUSSU_UPDATE_URL=https://.../update.json` 覆盖。

## 本次交付产物（NexusSU 1.0.0）

- `NexusSU_v1.0.0_10000-release.apk`：NexusSU 管理器 APK（release、R8 混淆压缩、NexusSU 密钥签名，versionCode 10000 / versionName 1.0.0，包名 `marin.nexussu.manager`，应用名 `NexusSU`）。
- `NexusSU-v1.0.0-source.zip`：fork 源码。
- `NexusSU-v1.0.0-lkm.zip`：aarch64 + x86_64 各 8 个 KMI 的 NexusSU `kernelsu.ko`（16 个，KSU_VERSION=10000）。
- 状态：仅编译校验，未在真机运行。
