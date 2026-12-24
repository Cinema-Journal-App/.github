# 影见 · Cinema Journal

[组织主页](https://github.com/Cinema-Journal-App) · [网页版](https://beetya.ng/movie/) · [素材与许可](ASSETS.md)

[profile/README.md](profile/README.md) 是公开主页。[profile/images](profile/images) 存放项目图标与各端文档使用的界面截图。更新截图时请使用[合成示例片库](https://github.com/Cinema-Journal-App/cinema-journal-core/blob/main/docs/p1/sample.json)。

## 开发目录

在同一父目录下执行下列命令。最后一个参数是本地目录名，供双端构建和互通测试直接引用。

```sh
git clone https://github.com/Cinema-Journal-App/cinema-journal-core.git yingjian-core
git clone https://github.com/Cinema-Journal-App/cinema-journal-swiftui.git cinema-journal-swiftui
git clone https://github.com/Cinema-Journal-App/cinema-journal-web.git movie-tracker
git clone https://github.com/Cinema-Journal-App/cinema-journal-android.git yingjian-android
git clone https://github.com/Cinema-Journal-App/cinema-journal-arkui.git yingjian-harmony
```

SwiftUI 和 Web 可独立开发。Android 和鸿蒙各需检出自己的客户端与共享核心。跨端互通测试在 `yingjian-core` 内运行 `scripts/test-interop.sh`。
