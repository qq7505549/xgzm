# 巡光桌面（XunGuangDesk）

安卓车机 / 手机桌面启动器，包名 `com.xgzm.launcher`。

## 最新版本

- **0.1.53**（versionCode 153，2026-12-26）——性能优化版
- 更新清单：`release/latest.json`
- 更新说明：`release/0.1.53/RELEASE_NOTES-0.1.53.md`
- APK：本地文件名 `巡光桌面-0.1.53.apk`（1,099,395 字节，MD5 `9532FFC42A1F5834A25554ADBAD64E4A`）；GitHub Release `v0.1.53` 附件名 `XunGuangDesk-0.1.53.apk`（同一文件）
- APK 分片：`release/0.1.53/apk.part01.b64 … apk.part09.b64`（base64 分片，按序拼接解码后与 APK 字节一致）

## App 内 GitHub 更新入口

设置 → 软件设置 → 关于软件 → 「软件更新 · GitHub」：
- 检查：读取本仓库 `releases/latest`（tag、说明、`.apk` 附件），同时读取 `release/latest.json` 合并 `md5` 与 `parts`；
- 下载：优先经 `api.github.com/.../contents` 读取 `parts` 分片（不依赖 `release-assets.githubusercontent.com`），失败再回退 Release 附件直链。

## 说明

- 本仓库只放发行说明、更新清单与 APK 分片；完整源码仅本地保留，不上传源码 ZIP。
- 同版本另一端为 Gitee：`gitee.com/xuribx/xgzm`（已同步 v0.1.53，附件仅 APK 与更新说明，不含源码 ZIP）。
- 历史版本：`v0.1.44` 发行版继续保留。
