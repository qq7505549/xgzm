# 巡光桌面 0.1.44 更新说明

- 版本：0.1.44（versionCode 144），包名 `com.xgzm.launcher`
- APK：本地 `巡光桌面-0.1.44.apk`（1,091,203 字节，MD5 `6DA32EA32A2870CB8C6C49C49BFE27DB`）；GitHub Release 附件名 `XunGuangDesk-0.1.44.apk`（同一文件）
- 源码：仅本地保留（`D:\AI 源码\XunGuangDesk`），按长期约定不上传源码 ZIP

这是 GitHub 发行版从 0.1.34 恢复发布后的第一个版本：Release 标签由错挂的 `v0.1.39` 纠正为 `v0.1.44`，并补齐 APK 附件与仓库内更新清单。

## 一、App 内 GitHub 更新链路（适配国内网络）

实测本机与手机网络：`api.github.com`、`github.com` 可直连；Release 附件实际存放的 `release-assets.githubusercontent.com`、以及 `raw.githubusercontent.com`、`objects.githubusercontent.com` 均连接超时或被重置。旧版下载链路依赖 Release 附件直链，因此即使 Release 正确也无法在 App 内下载。

0.1.44 的 `Updater.java` 改为：

1. **GitHub 检查阶段**：`releases/latest` 成功后仍会读取仓库内更新清单 `release/latest.json`（经 `api.github.com/.../contents` + `Accept: application/vnd.github.raw`，不跳转 `raw.githubusercontent.com`）；清单与 Release 同 tag 时合并 `md5` 与分片列表 `parts`。
2. **GitHub 下载阶段**：`parts` 非空时优先按分片下载（每片都是 `api.github.com` 上的 base64 文本），拼接解码后做 MD5 校验；分片缺失或失败才退回 Release 附件直链。Gitee 频道保持直链优先、失败再试分片。
3. 空地址报错文案改为「GitHub Releases 附件与仓库分片均缺失」。

本仓库 `release/0.1.44/` 下的 `apk.part01.b64 … apk.part08.b64` 即 0.1.44 APK 的 base64 分片（每片 181,872 字符，最后一片 181,836 字符），解码后与 APK 完全一致。

## 二、拾音灯

### 1. 贴边亮芯不再发白（用户反馈「中间那白道」）

0.1.43 已按「拾音氛围灯」App 形态把拾音灯重做为桌面最左/最右边缘的粉紫渐变光柱（连续柔光 + 幻彩流动 + LED 分段，颜色全部为 HSV 纯色）。0.1.44 在此基础上：

- 贴边核心色 `cCore` 改为同色系更深一档：饱和度 `min(100, sat + 10)`、亮度 `max(30, bright - 6)`（默认 82/82 → 92/76），不再出现偏白的亮芯；
- 贴边峰值不透明度下调：连续模式 `aEdge = 0.36 + 0.20·rp + 0.14·beat`（原 0.44 + 0.26 + 0.16），LED 分段模式同步下调；中段与溢光羽化仍沿用原 `cMid / cTip`（饱和度 −4 / −8）与 `FALL[]` 衰减，保留紫粉柔光与鼓点伸展。

### 2. 开启拾音灯后的点击穿透（0.1.43 已修复并真机确认）

全屏悬浮层 `PickupOverlay` 使用 `FLAG_NOT_FOCUSABLE | FLAG_NOT_TOUCHABLE | FLAG_NOT_TOUCH_MODAL | FLAG_LAYOUT_IN_SCREEN | FLAG_LAYOUT_NO_LIMITS`，不注册任何触摸热区。0.1.43 真机实测：音乐播放、拾音灯开启（悬浮层在窗口栈中位于高德悬浮窗之上）时，点设置齿轮打开设置、点音乐卡暂停/播放、点高德浮窗内「搜索目的地」打开搜索页均正常。0.1.44 未改动悬浮层与窗口层级。

### 3. 位置与布局约束（保持不变）

- 拾音灯位于整个桌面最左、最右边缘，纵向覆盖顶栏下沿到底栏上沿（y = 50dp … DH − 85dp）；壁纸布局在壁纸之上、桌宠/小组件之下，分屏布局绘制在卡片之上且不进入卡片内容区。
- 音乐卡距左边缘 5dp、地图卡距右边缘 5dp；用户拖动后的卡片位置、宽度与布局持久化均不改动；`pickupReserve = 0`。

## 三、GitHub 仓库同步

- Release `v0.1.44`：标题、正文、APK 附件均更新为 0.1.44（原为 ID 497887693，错挂 tag `v0.1.39`、标题 0.1.34、无附件）；附件名 `XunGuangDesk-0.1.44.apk`。
- `release/latest.json`：version 0.1.44 / tag v0.1.44 / version_code 144 / md5 / size / url / parts / notes 全部指向 0.1.44。
- `release/0.1.44/RELEASE_NOTES-0.1.44.md`：本文件。
- `README.md` 同步为 0.1.44。
- Gitee（`gitee.com/xuribx/xgzm`）已同步发布 `v0.1.44`（Release id 1516947，2026-12-26）：附件只有 APK 与更新说明，源码 ZIP 不上传；本仓库只放发行说明、更新清单与 APK 分片。

## 四、验证与未覆盖项

已验证：
- 0.1.44 APK 由 `build.ps1` 重新构建（versionCode 144），dex 内已包含 0.1.44 新增文案与分片下载逻辑；
- 仓库内 8 个分片按序拼接、Base64 解码后为 1,091,203 字节，MD5 与 APK 一致；
- 0.1.43 真机（华为 DUB-AL00a，Android 8.1，1520×720）验收记录见 `0.1.43` 更新说明：拾音灯默认效果、设置页各控件、点击穿透均已实测。
- 0.1.44 真机复测（同机，2026-12-26）：安装 vc144 成功且保留原布局；巡光音乐播放时拾音灯状态「拾音中 · 巡光音乐」，点底栏设置齿轮打开设置、点底栏暂停成功（`media_session state=2`），点击穿透正常；亮芯 2× 放大与逐列取色无白线（左侧贴边核心带均值约 RGB(190,153,178)）；设置页「软件更新 · GitHub」点「检查更新」消耗 2 次 `api.github.com` 请求并返回「当前已是最新版本（0.1.44）」。

未覆盖 / 沿用未验证项：
1. 0.1.43 起拾音灯的新参考视频（「拾音氛围灯」，抖音 7719343732893676453）未做逐帧并排比对，默认色相、伸展幅度以实看为准；
2. 设置页 12 条滑块中除色相偏移、高度占比外，其余 10 条尚未逐条真机拖动；
3. 「开机自启动」未做杀进程冷启动验证；
4. 未在 Android 16 实机复测（仅 Android 8.1）；
5. Gitee 已同步 v0.1.44（Release id 1516947，附件 APK + 更新说明，无自传源码 ZIP）。
