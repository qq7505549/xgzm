# 巡光桌面 0.1.53 更新说明

- 版本：0.1.53（versionCode 153），包名 `com.xgzm.launcher`
- APK：本地 `巡光桌面-0.1.53.apk`（1,099,395 字节，MD5 `9532FFC42A1F5834A25554ADBAD64E4A`）；GitHub Release 附件名 `XunGuangDesk-0.1.53.apk`（同一文件）
- 源码：仅本地保留（`D:\AI 源码\XunGuangDesk`），按长期约定不上传源码 ZIP

本版为 0.1.44 之后的纯性能优化版本，不改界面外观、交互逻辑、音源调度、卡片布局与拾音灯约束。

## 一、主要改动（0.1.45 → 0.1.53）

1. **拾音灯悬浮层**（`PickupLight.java` / `PickupOverlay.java`）：边缘光柱由逐帧渐变改为烘焙位图（连续柔光 / LED 分段各 1 张），`hsvColor` 无分配实现；`PickupOverlay` 增加 `signature()` 签名去重，待机态不再重绘；`LightView.onDraw` 每 4 s 输出 XgPerf `avgDraw`。公开 API / 常量 / `Cfg` 签名保留。
2. **拾音引擎**（`PickupEngine.java`）：`rawFrame` 缓冲复用；`hasPermissionCached` 加 800 ms TTL。
3. **桌面绘制层缓存**（`DeskView.java`）：新增 `blitLayer()` 设备像素 1:1 直拷（不透明层 `setHasAlpha(false)`）；整层缓存舞台底 `stageBmp`、音乐卡封面+渐变合成层 `cardLayerBmp`、封面渐变叠加 `covGradBmp`（kbQ 40→16 档）、右卡底 `rcBmp`、地图卡整卡 `wgBmp`（命中区每帧另补 `addHit`）、顶栏底 `topBgBmp`、底栏底 `dockBgBmp`；频谱 35 条按高度档位烘焙 66 张小位图；图标 `iconCache` / `drawIconRaw`；命中区 Hit 池化；XgPerf 分段计时（诊断日志每 4 s 两行）。
4. **媒体桥封面去重（根因修复）**（`MediaBridge.java`）：每次通知刷新都 `clampCover` 生成新 `Bitmap` 对象（同曲还反复取图/解码 URI 流），导致音乐卡封面层引用每帧变化、0.8 s 交叉淡入反复触发、封面合成层 4 s 内重建 24～31 次。新增 `setArt(Bitmap)` / `sameArt(Bitmap,Bitmap)`（16 像素采样指纹去重，像素相同沿用旧对象）；`publishUnbound` / `refreshNow` 在 `sameTitle && art != null` 时直接沿用旧封面跳过取图/解码；`publishTrack` / `syncSelfIfNeeded` 改调 `setArt`。
5. **权限查询缓存**（`PickupOverlay.java`）：`canShow` 加 1500 ms TTL 静态缓存 + `invalidateCanShow()`。

## 二、真机实测（HUAWEI DUB-AL00a，Android 8.1，1520×720，同机同口径）

| 指标 | 0.1.44 基线 | 0.1.53 | 实测倍数 |
|---|---|---|---|
| 拾音灯悬浮层 RenderThread（0.1.45 单轮后） | ≈124% | 9.3% | 约 13× |
| 整进程 CPU（top） | 124%～127% | 47%～50%（复测单次 58.8%） | 约 2.5× |
| gfxinfo 15 s 帧时间 p50 | 129 ms | 36 ms（12-26 12:18 复测 34 ms） | 约 3.6～3.8× |
| gfxinfo 15 s 帧时间 p90 | 150 ms | 44 ms（复测 42 ms） | 约 3.4～3.6× |
| gfxinfo 15 s p95 / p99 | — | 48 / 65 ms（复测 46 / 65 ms） | — |
| 桌面 onDraw 单帧（XgPerf 4 s 平均） | 47.1 ms（0.1.46 首次分段） | 23.8～25.9 ms（复测 25.3 ms） | 约 1.8～2.0× |
| 冷启动 am start -W（3 次） | 843 / 830 / 776 ms | 823 / 828 / 829 ms | 持平 |

- 线程采样（/proc/<pid>/task/*/stat 10 s）：main 50.4%、RenderThread 23.5%、Jit 1.1%。
- XgPerf 稳态：total 31.0 / 25.9 / 23.8 ms（split 11.4：music 6.6、right 1.8、spec 0.8；top 2.3；dock 3.0；tick 0.5）；复测 total 25.3 ms，mcov 2.4 ms，LightView avgDraw 1.70 ms。
- **如实说明**：未达到「100 倍」，以上为分项实测倍数；帧时间仍高于 16.7 ms，Janky 仍约 99%～100%，未达 60 fps；冷启动无提升。

## 三、锁定约束未动

- 拾音灯：位于桌面最左/最右边缘（顶栏 50 dp 下沿到底栏 85 dp 上沿，壁纸之上、卡片/桌宠/组件之下，`pickupReserve=0`），全屏悬浮层无触摸热区、点击穿透，紫粉柔光、无中间白亮芯（颜色公式沿用 0.1.44）。
- 卡片布局：音乐卡距左 5 dp、地图卡距右 5 dp，拖动尺寸与布局持久化不变。
- 桌宠：固定奶白暖橙围巾小狐狸；底栏沿用原状态栏；音源调度与 `Updater.java` 未改。

## 四、验证与未覆盖项

已验证：
- APK：`build.ps1` 构建产物，`aapt2 dump badging` versionName=0.1.53 / versionCode=153，MD5 `9532FFC42A1F5834A25554ADBAD64E4A`；真机安装后 `dumpsys package` 一致（lastUpdateTime=2026-12-26 12:12:23）。
- 桌面截图与 0.1.44/0.1.45 一致（左侧音乐卡、右侧高德地图已贴入、顶栏底栏正常、两侧待机淡紫柔光无白亮芯）。
- 点击穿透：真机点底栏设置齿轮正常打开设置页（`perf\xg_0153_tapgear.png`），点右上 X 关闭后桌面恢复、高德浮窗仍贴卡。
- GitHub 仓库分片：`release/0.1.53/apk.part01~09.b64` 经 `api.github.com/.../contents?ref=main` 取回、拼接解码后 1,099,395 字节，MD5 与 APK 一致。

未覆盖：
1. 拾音灯「拾音中（随音乐律动）」状态未在 0.1.53 单独真机复现（LightView avgDraw 1.70 ms 为待机态同一 `drawContinuous` 路径实测；0.1.44 播放态截图与穿透测试仍有效）；
2. 设置页各控件、歌词墙、沉浸音乐页、壁纸布局与桌宠拖动未逐项真机回归（改动为纯绘制层缓存，未改交互逻辑）；
3. App 内 GitHub 分片「发现新版本 → 下载 → 校验 → 安装」未做完整真机演练（沿用 0.1.44 说明）；
4. 未在 Android 16 实机复测。

## 五、发布同步

- Gitee（`gitee.com/xuribx/xgzm`）：已发布 `v0.1.53`，附件仅 `巡光桌面-0.1.53.apk` 与 `巡光桌面-0.1.53-更新说明.md`，源码 ZIP 不上传。
- GitHub（`qq7505549/xgzm`）：Release `v0.1.53` 附件 `XunGuangDesk-0.1.53.apk`；仓库 `release/latest.json`、`release/0.1.53/RELEASE_NOTES-0.1.53.md`、`release/0.1.53/apk.part01~09.b64`、`README.md` 同步为 0.1.53；本仓库只放发行说明、更新清单与 APK 分片，不含源码。
