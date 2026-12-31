# NexusSU

NexusSU 是基于 [KernelSU](https://github.com/tiann/KernelSU) v3.3.2 的衍生版 Root 方案。

- 应用名：NexusSU
- 包名：`marin.nexussu.manager`
- 版本：`1.0.0`（versionCode `10000`，独立版本序列，不再沿用上游 `30000 + 提交数`）
- 签名证书：`CN=NexusSU`，SHA-256 `aa21a2a180baee0e89aff34fb574b493e7518387084f59e34483a85e2afdc83c`
- 内核模块：aarch64 / x86_64 各 8 个 KMI `kernelsu.ko`（KSU_VERSION=10000），riscv64 仅管理器内 ksud（无 LKM）

## 更新清单

管理器只检查 NexusSU 自己的更新清单，不访问官方 KernelSU 的更新源：

- 清单地址：`https://raw.githubusercontent.com/KitagawaMar1n/NexusSU/main/update.json`
- 格式：

```json
{
  "versionCode": 10000,
  "versionName": "1.0.0",
  "downloadUrl": "https://github.com/KitagawaMar1n/NexusSU/releases/latest",
  "changelog": "更新说明"
}
```

发布新版本时：上传 APK 到 Releases，并把 `update.json` 的 `versionCode` / `versionName` / `downloadUrl` / `changelog` 更新为新版本即可，管理器会在首页或设置「立即检查更新」中提示。

## 说明文档

详见 [NexusSU.md](NexusSU.md)。
