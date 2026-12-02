# 红果TV · 各系统安装指南

<!-- hongguo-platform-navigation:start -->
| 选择终端 | 操作系统与安装方式 |
|---|---|
| [红果WEB](https://github.com/ILikeVideo/HongGuoWeb) | [Windows](https://ilikevideo.github.io/HongGuoWeb/#windows) · [macOS](https://ilikevideo.github.io/HongGuoWeb/#macos) · [Ubuntu / Linux](https://ilikevideo.github.io/HongGuoWeb/#ubuntu) · [Chrome / Edge](https://ilikevideo.github.io/HongGuoWeb/#browsers) |
| [红果PC](https://github.com/ILikeVideo/HongGuoPC) | [Windows](https://ilikevideo.github.io/HongGuoPC/#windows) · [macOS · Apple 芯片](https://ilikevideo.github.io/HongGuoPC/#macos) · [macOS · Intel](https://ilikevideo.github.io/HongGuoPC/#macos) · [Ubuntu](https://ilikevideo.github.io/HongGuoPC/#ubuntu) |
| [红果移动版](https://github.com/ILikeVideo/HongGuoMobile) | [Android](https://ilikevideo.github.io/HongGuoMobile/#android) · [iPhone](https://ilikevideo.github.io/HongGuoMobile/#ios) · [iPad](https://ilikevideo.github.io/HongGuoMobile/#ipados) · [鸿蒙](https://ilikevideo.github.io/HongGuoMobile/#harmony) |
| [红果TV](https://github.com/ILikeVideo/HongGuoTV) | [Android TV](https://github.com/ILikeVideo/HongGuoTV/blob/master/PLATFORMS.md#android-tv) · [三星 Tizen](https://github.com/ILikeVideo/HongGuoTV/blob/master/PLATFORMS.md#samsung) · [LG webOS](https://github.com/ILikeVideo/HongGuoTV/blob/master/PLATFORMS.md#lg) · [Apple TV · 投屏](https://github.com/ILikeVideo/HongGuoTV/blob/master/PLATFORMS.md#apple-tv) |
<!-- hongguo-platform-navigation:end -->


选择设备实际使用的系统。Android APK、三星 WGT 和 LG IPK 是不同安装包，不能互换。

| 系统 | 本批测试包 | 安装方式 |
|---|---|---|
| Android TV | [2.0.1 APK](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.1-beta/hongguo-tv-2.0.1-android.apk) | 通过系统安装器安装，可覆盖同包名同签名旧版 |
| 三星 Tizen | [2.0.1 未签名 WGT](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.1-beta/hongguo-tv-2.0.1-tizen-unsigned.wgt) | 使用目标设备证书重新签名后开发者安装 |
| LG webOS | [2.0.1 IPK](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.1-beta/hongguo-tv-2.0.1-webos.ipk) | 通过 Developer Mode 与 webOS 工具安装 |
| Apple TV | [屏幕镜像教程](#apple-tv) | iPhone、iPad 或 Mac 系统镜像，不提供 tvOS 安装包 |

[本批校验文件](https://github.com/ILikeVideo/HongGuoTV/releases/download/v2.0.1-beta/SHA256SUMS) · [当前正式版](https://tv-admin.curatedlifefinds.com/download/latest.apk)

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

**[Tizen 开发者测试包](https://github.com/ILikeVideo/HongGuoTV/releases/tag/v2.0.1-beta)**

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

**[webOS 开发者测试包](https://github.com/ILikeVideo/HongGuoTV/releases/tag/v2.0.1-beta)**

1. 在 LG 电视安装并打开 Developer Mode 应用，使用自己的开发者账号启用开发模式。
2. 电视和电脑连接同一网络；在电脑安装 LG 官方 webOS CLI。
3. 使用 ares-setup-device 添加电视，按电视显示的信息配置设备地址与密钥连接。
4. 下载 IPK，使用 ares-install 将安装包安装到刚配置的电视。
5. 从应用列表或 ares-launch 启动 com.hongguo.client.tv。

开发者安装的保留期限以电视 Developer Mode 应用当前显示为准。IPK 仅用于 webOS，不能在 Android 或三星系统上安装。

官方说明：[LG webOS 开发工具](https://webostv.developer.lge.com/develop/tools/cli-introduction)

<a id="apple-tv"></a>
## Apple TV · 屏幕镜像

Apple TV 不安装 Android APK。本轮提供 iPhone / iPad 或 Mac 的网页观看及系统屏幕镜像方式。

1. 让 Apple TV 与 iPhone、iPad 或 Mac 连接同一 Wi-Fi。
2. 在手机或电脑浏览器打开[红果网页版](https://ilikevideo.github.io/HongGuoWeb/)。
3. 打开系统控制中心，选择“屏幕镜像”，再选择自己的 Apple TV。
4. 在原设备控制播放；结束后从控制中心停止镜像。

这属于系统镜像方式，不是 tvOS 原生安装包。

## 其他系统

支持 Android APK 且达到最低版本的 Fire OS 等设备可以按 Android 路径核对安装；Roku、Vega OS、非 Android VIDAA 等系统不能使用本仓库的 Android APK。暂未提供这些系统的原生安装包。
