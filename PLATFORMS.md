# 红果TV · 各系统安装指南

<!-- hongguo-platform-navigation:start -->
| 选择终端 | 描述 | 浏览器／操作系统与安装方式 |
|---|---|---|
| [红果Web](https://github.com/ILikeVideo/HongGuoWeb) | 网页版与网页插件，在浏览器中直接观看 | [Chrome](https://hongguoweb.curatedlifefinds.com/#chrome) · [Edge](https://hongguoweb.curatedlifefinds.com/#edge) · [360 浏览器](https://hongguoweb.curatedlifefinds.com/#browser-360) · [QQ 浏览器](https://hongguoweb.curatedlifefinds.com/#qq) · [UC 电脑版](https://hongguoweb.curatedlifefinds.com/#uc) · [星愿浏览器](https://hongguoweb.curatedlifefinds.com/#twinkstar) · [夸克电脑版](https://hongguoweb.curatedlifefinds.com/#quark) |
| [红果PC](https://github.com/ILikeVideo/HongGuoPC) | 电脑安装版，支持 Windows、macOS、Ubuntu | [Windows](https://hongguopc.curatedlifefinds.com/#windows) · [macOS · Apple 芯片](https://hongguopc.curatedlifefinds.com/#macos) · [macOS · Intel](https://hongguopc.curatedlifefinds.com/#macos) · [Ubuntu](https://hongguopc.curatedlifefinds.com/#ubuntu) |
| [红果Mobile](https://github.com/ILikeVideo/HongGuoMobile) | 手机和平板，支持 Android 安装、iOS 主屏幕和浏览器直接观看 | [Android](https://hongguomobile.curatedlifefinds.com/#android) · [iPhone](https://hongguomobile.curatedlifefinds.com/#ios) · [iPad](https://hongguomobile.curatedlifefinds.com/#ipados) · [网页版](https://hongguo-mobile-client.pages.dev/app/) |
| [红果TV](https://github.com/ILikeVideo/HongGuoTV) | 电视及电视盒子，支持 Android TV、三星 Tizen、LG webOS | [Android TV](https://hongguotv.curatedlifefinds.com/#android-tv) · [三星 Tizen](https://hongguotv.curatedlifefinds.com/#samsung) · [LG webOS](https://hongguotv.curatedlifefinds.com/#lg) |
<!-- hongguo-platform-navigation:end -->


选择设备实际使用的系统。Android APK、三星 WGT 和 LG IPK 是不同安装包，不能互换。

| 系统 | 当前下载 | 安装方式 |
|---|---|---|
| Android TV | [2.0.118 正式版 APK](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.118/hongguotv-2.0.118-release.apk) | 通过系统安装器安装，可覆盖同包名同签名旧版 |
| 三星 Tizen | [2.0.119 未签名 WGT](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.119-tv-beta/hongguo-tv-2.0.119-tizen-unsigned.wgt) | 使用目标设备证书重新签名后开发者安装 |
| LG webOS | [2.0.119 IPK](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.119-tv-beta/hongguo-tv-2.0.119-webos.ipk) | 通过 Developer Mode 与 webOS 工具安装 |

[三星和 LG 校验文件](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.119-tv-beta/SHA256SUMS) · [当前正式版](https://tv-admin.curatedlifefinds.com/download/latest.apk)

<a id="android-tv"></a>
## Android TV / Google TV / Android 电视盒子

**[下载当前正式 APK](https://tv-admin.curatedlifefinds.com/download/latest.apk)** · [全部版本](https://github.com/ILikeVideo/HongGuoTV/releases) · [分品牌图文教程](https://hongguotv.curatedlifefinds.com/install/)

1. 在电视设置中确认 Android 8.0 及以上，并确认设备允许安装本地 APK。
2. 下载 APK，通过 U 盘或同网文件传输工具发送到电视。
3. 在电视文件管理器中打开 APK，按系统提示授权当前文件工具并安装。
4. 打开红果TV。同包名、同正式签名的安装包可以覆盖升级并保留数据。

小米、海信、TCL、索尼及各类盒子请按实际系统选择，品牌名称本身不代表可以安装 APK。

<a id="samsung"></a>
## 三星电视 · Tizen

**[Tizen 开发者测试包](https://github.com/ILikeVideo/HongGuoTV/releases/tag/v2.0.119-tv-beta)**

适用于支持 Web 应用开发安装的三星 Tizen 电视。该方式需要电脑、电视开发者模式和匹配目标设备的证书；不通过电视 U 盘安装 APK。

1. 在电脑安装三星官方 Tizen 工具与 TV 扩展。
2. 按三星文档在电视启用 Developer Mode，设置开发电脑地址，并让电脑和电视处于同一网络。
3. 使用 Certificate Manager 登录自己的三星开发者账号，创建或选择包含目标电视的证书配置。
4. 下载本仓库的 WGT 测试包，在工具中按自己的证书配置重新签名，再安装到已连接的电视。
5. 安装后从电视应用或开发工具启动红果TV。

下载页会明确包的签名状态。未签名 WGT 需要先完成设备签名，不能直接宣称为适合所有三星电视的通用安装包。

官方说明：[命令行打包与重新签名](https://developer.samsung.com/smarttv/develop/getting-started/using-sdk/command-line-interface.html) · [创建证书](https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/creating-certificates.html)

<a id="lg"></a>
## LG 电视 · webOS

**[webOS 开发者测试包](https://github.com/ILikeVideo/HongGuoTV/releases/tag/v2.0.119-tv-beta)**

1. 在 LG 电视安装并打开 Developer Mode 应用，使用自己的开发者账号启用开发模式。
2. 电视和电脑连接同一网络；在电脑安装 LG 官方 webOS CLI。
3. 使用 ares-setup-device 添加电视，按电视显示的信息配置设备地址与密钥连接。
4. 下载 IPK，使用 ares-install 将安装包安装到刚配置的电视。
5. 从应用列表或 ares-launch 启动 com.hongguo.client.tv。

开发者安装的保留期限以电视 Developer Mode 应用当前显示为准。IPK 仅用于 webOS，不能在 Android 或三星系统上安装。

官方说明：[LG webOS 开发工具](https://webostv.developer.lge.com/develop/tools/cli-introduction)

## 其他系统

支持 Android APK 且达到最低版本的 Fire OS 等设备可以按 Android 路径核对安装；Roku、Vega OS、非 Android VIDAA 等系统不能使用本仓库的 Android APK。暂未提供这些系统的原生安装包。
