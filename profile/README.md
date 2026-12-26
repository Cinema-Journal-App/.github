<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cinema-Journal-App/.github/main/profile/images/AppIcon-Dark.png">
    <img src="https://raw.githubusercontent.com/Cinema-Journal-App/.github/main/profile/images/AppIcon.png" alt="影见" width="92">
  </picture>
</p>
<h1 align="center">影见 · Cinema Journal</h1>
<p align="center">
  记下每一次走进电影院。<br>
  <em>A personal journal for every trip to the cinema.</em>
</p>
<p align="center">
  <a href="https://beetya.ng/cinemajournal"><strong>影见官网</strong></a> ·
  <a href="https://beetya.ng/movie/"><strong>打开网页版</strong></a> ·
  <a href="https://github.com/Cinema-Journal-App/cinema-journal-web/issues">反馈问题</a> ·
  <a href="https://github.com/Cinema-Journal-App/cinema-journal-swiftui/blob/main/docs/sync-protocol.md">同步协议</a>
</p>

<p align="center">
  <a href="https://github.com/Cinema-Journal-App/cinema-journal-android"><img alt="Android 上《银河漫游》和《雾港来信》的票根" width="29%" src="https://raw.githubusercontent.com/Cinema-Journal-App/.github/main/profile/images/android-records.webp"></a>
  &nbsp;
  <a href="https://github.com/Cinema-Journal-App/cinema-journal-swiftui"><img alt="iPhone 上的放映模式，正在回看《夏日终曲》" width="29%" src="https://raw.githubusercontent.com/Cinema-Journal-App/.github/main/profile/images/ios-screening.webp"></a>
  &nbsp;
  <a href="https://github.com/Cinema-Journal-App/cinema-journal-arkui"><img alt="鸿蒙上的《雾港来信》场次详情，渡船海报下是上海场的票根" width="29%" src="https://raw.githubusercontent.com/Cinema-Journal-App/.github/main/profile/images/harmony-detail.webp"></a>
</p>
<p align="center"><sub>Android · 票根　 /　 iOS · 放映　 /　 HarmonyOS · 场次详情</sub></p>

同一部电影，第一次看坐在第几排？重映那天，又是在哪座城市？

影见为每一场观影留一张票。拍下票根，或手动记下影院、座位和散场时的感想。按月份翻看海报，沿地图找回去过的影院，年末再把这一年的电影做成一张长图。

## 选择平台

| 平台 | 项目 | 开发技术 |
| --- | --- | --- |
| iPhone · iPad | [cinema-journal-swiftui](https://github.com/Cinema-Journal-App/cinema-journal-swiftui) | Swift · SwiftUI |
| Android | [cinema-journal-android](https://github.com/Cinema-Journal-App/cinema-journal-android) | Kotlin · Jetpack Compose |
| HarmonyOS NEXT | [cinema-journal-arkui](https://github.com/Cinema-Journal-App/cinema-journal-arkui) | ArkTS · ArkUI |
| 浏览器 · macOS · Windows | [cinema-journal-web](https://github.com/Cinema-Journal-App/cinema-journal-web) | React · TypeScript · Tauri |
| Android 与鸿蒙共享核心 | [cinema-journal-core](https://github.com/Cinema-Journal-App/cinema-journal-core) | Rust · UniFFI · N-API |

## 把片库带到另一台设备

观影记录默认保存在本机。换设备可以导出完整备份，在新设备上导入。经常在多端切换时，可在支持同步的客户端配置自己的 WebDAV 网盘。公开网页提供演示，网页同步需要自行部署代理。

**完整备份可能包含明文 TMDB 和 OMDb 密钥。** 票根原图保留在本机。反馈问题时请用[示例片库](https://github.com/Cinema-Journal-App/cinema-journal-core/blob/main/docs/p1/sample.json)复现，避免公开个人票根、备份或凭据。

[网页与 iOS 隐私政策](https://beetya.ng/movie/privacy) · [Android 隐私政策](https://beetya.ng/movie/privacy-android) · [素材与许可](https://github.com/Cinema-Journal-App/.github/blob/main/ASSETS.md)
