# 在线影视 · 安装包发布

本仓库只放说明，**安装包全部在 [Releases](https://github.com/linas09828-spec/tv-player-releases/releases/latest)**，每次更新发一个新版本，旧版本也能回退下载。

## 下载最新版（链接固定，永远指向最新）

| 平台 | 文件 | 安装方法 |
|---|---|---|
| iOS / iPadOS（iOS 16+） | [zaixian-yingshi.ipa](https://github.com/linas09828-spec/tv-player-releases/releases/latest/download/zaixian-yingshi.ipa) | 未签名，用 TrollStore / Sideloadly / 爱思助手自签安装 |
| macOS（12+，含 2014 款 Intel） | [ZaixianYingshi-mac.zip](https://github.com/linas09828-spec/tv-player-releases/releases/latest/download/ZaixianYingshi-mac.zip) | 解压，把“在线影视.app”拖进“应用程序”，第一次右键→打开 |
| Android / Android TV | [ZaixianYingshi-android.apk](https://github.com/linas09828-spec/tv-player-releases/releases/latest/download/ZaixianYingshi-android.apk) | 直接安装，正式签名可覆盖升级 |
| Windows 10/11 x64 | [ZaixianYingshi-win-x64.zip](https://github.com/linas09828-spec/tv-player-releases/releases/latest/download/ZaixianYingshi-win-x64.zip) | 解压运行 ZaixianYingshi.exe（需 .NET 8 桌面运行时） |

## App 内更新

App 启动时读取 [latest.json](https://github.com/linas09828-spec/tv-player-releases/releases/latest/download/latest.json)，比对版本号：

- **macOS / Windows / Android**：提示后自动下载并安装新版。
- **iOS**：自签应用无法自行安装，提示有新版并打开下载链接，下载后重新自签覆盖安装（数据保留）。

`latest.json` 格式：

```json
{
  "version": "1.2.0",
  "build": 120,
  "date": "2026-12-10",
  "notes": "本次更新内容",
  "assets": {
    "ios":     { "url": "…/zaixian-yingshi.ipa",           "sha256": "…", "size": 0 },
    "mac":     { "url": "…/ZaixianYingshi-mac.zip",        "sha256": "…", "size": 0 },
    "android": { "url": "…/ZaixianYingshi-android.apk",    "sha256": "…", "size": 0 },
    "windows": { "url": "…/ZaixianYingshi-win-x64.zip",    "sha256": "…", "size": 0 }
  }
}
```

## 这是什么

纯播放器外壳，不带源、不登录、无后端：点播源、直播订阅、音乐台、电台都由使用者自己在 App 里添加，只存本机。覆盖安装保留数据，删除重装需重新添加。

影视（接口源/网站源、多源合并）· 直播（m3u/txt 订阅）· 音乐（Subsonic、洛雪/MusicFree 脚本）· 全球广播 · 云盘（WebDAV/Emby/Jellyfin/Plex/SMB/FTP/123云盘）· KTV · 听书 · YouTube · 抓视频 · 开发工具

## 免责声明

本 App 仅为播放器外壳，不提供任何内容或源；源和订阅均由使用者自行添加，仅存于本机；内容版权归源提供方所有，请合法使用。
