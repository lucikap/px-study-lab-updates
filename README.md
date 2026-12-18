# px-study 实验版更新仓库

本仓库只发布 **px-study 实验版 APK** 和更新清单 `latest.json`，**不包含源码**。

- 更新清单（App 启动时匿名读取）：
  https://github.com/lucikap/px-study-lab-updates/releases/latest/download/latest.json
- GitHub Releases：https://github.com/lucikap/px-study-lab-updates/releases
- `latest.json` 字段：`versionCode`、`versionName`、`apkUrl`、`releaseUrl`、`notes`、`publishedAt`、`apkSha256`
- 客户端按 `versionCode` 严格大于本地版本判断是否提示更新；点击“下载更新”由系统浏览器打开 `apkUrl`。

发布由本地 `scripts/publish_lab_update.py` 完成（APK + latest.json 作为 Release 资源上传；不上传源码）。
