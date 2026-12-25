# 巡光桌面 0.1.34 更新说明

- 版本：0.1.34（versionCode 134），包名 `com.xgzm.launcher`
- APK：`巡光桌面-0.1.34.apk`（1,074,819 字节，MD5 `75E58E1B41B736525175AF073066EAE1`）
- 源码：仅本地保留（`D:\AI 源码\XunGuangDesk`），按长期约定不上传源码 ZIP

## 一、新增：设置内 GitHub 更新检查与下载入口

1. **设置 → 软件设置 → 关于软件**新增「软件更新 · GitHub」卡片，与「软件更新 · Gitee」并列，两张卡片各自独立显示状态，并各自带「检查更新 / 立即更新 / 立即安装」按钮。
2. **GitHub 更新源**：读取 `github.com/qq7505549/xgzm` 的 Releases 最新发行版（`tag_name`、`body` 与 `.apk` 附件）；仓库暂无 Release 时回退读取仓库内更新清单 `release/latest.json`（本仓库当前即此状态）。
3. **进入桌面自动检查**两个更新源（Gitee + GitHub），任一源发现更高版本都会弹窗提示，可一键下载并拉起系统安装器；两个源都有新版本时取版本更高者提示。
4. **关于软件页支持上下拖动滚动**，完整展示两张更新源卡片与更新说明。
5. **下载与安装按源隔离**：Gitee 用 `update_gitee.apk`、GitHub 用 `update_github.apk`，互不覆盖；安装使用既有 `content://com.xgzm.launcher.apk/` 通道。

## 二、保留 0.1.33 修复（未回退）

- 实验室「自动获取播放器」开关持久化：大退重进仍保持开启，四个后台播放器自动跟随；
- 巡光音乐播放页内外进度 / 状态同步；上一曲 / 播放暂停 / 下一曲三键等大；
- 85dp 底栏、去音量键、按键最大化不变；底栏美化继续暂停。

## 三、发布状态

- **GitHub**：本仓库已通过 GitHub 授权插件推送 `release/latest.json` 与 `release/0.1.34/RELEASE_NOTES-0.1.34.md`。GitHub Release（含 APK 附件）尚未创建：当前 GitHub 授权插件只能读 Releases、提交仓库文本文件，没有创建 Release / 上传附件的工具，本机浏览器也未登录 GitHub。在 GitHub 网页 Releases 新建 `v0.1.34` 并上传 `dist\巡光桌面-0.1.34.apk` 后，App 的 GitHub 更新源会自动改读 Release 附件。
- **Gitee**：Gitee OpenAPI 令牌缺失（401），0.1.34 未上传 Gitee；需在 Gitee 插件侧重新授权访问令牌后再发布 `v0.1.34`（APK + 本说明，不含源码 ZIP）。
