# mazda-command-release

**马自达云控（Mazda Command）OTA 分发仓库**（公开，只存放版本清单与安装包，源码不在这里）。

## 结构

| 路径 | 内容 |
|---|---|
| `update.json` | 最新版本清单：版本号、大小、MD5、下载地址与更新说明 |
| `releases/tag/vX.Y` | 每个版本一个 Release，附件为 `MazdaCommand_X.Y.apk` |

## 当前版本

以根目录 [`update.json`](update.json) 为准，始终指向最新版本；历史版本见 Releases。

## update.json 字段

```json
{
  "versionName": "0.63",
  "versionCode": 27,
  "size": 3533356,
  "md5": "安装包 MD5",
  "publishedAt": "YYYY-MM-DD",
  "apk": "安装包下载地址",
  "notes": "更新说明，支持 \\n 换行"
}
```

## 客户端更新流程

1. 并发拉取多个源上的 `update.json`（码云镜像 / GitHub raw / 加速镜像），取 `versionCode` 最大的一份；
2. 与本地版本比较，有新版本时展示更新说明；
3. 支持断点续传下载 APK，完成后做大小 / MD5 校验并拉起系统安装；
4. 应用内「关于 → 更新日志」同时内置各版本完整更新记录。

## 说明

本仓库仅用于个人车辆的自用客户端更新分发，与马自达 / 原厂无关；请遵守当地法律法规。
