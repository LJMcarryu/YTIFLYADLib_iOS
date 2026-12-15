# 版本记录

<!-- ifly-formal-metadata:start -->
当前版本：`6.6.2-beta.1`。发布状态与验证范围以 `release-state.json` 和本版发布记录为准。

<!-- ifly-release-status: {"version":"6.6.2-beta.1","status":"FORMAL","distribution":"tos","releaseUrl":"https://download-adsdk.voiceads.cn/ios_sdk/6.6.2-beta.1/yt/release-record.json"} -->
<!-- ifly-formal-metadata:end -->

## [6.6.2-beta.1] - 发布说明

SDK 自动生成的请求 ID 已改为 `AD_<UUID>`。如需获取请求时间，请读取时间字段。自行传入请求 ID 的接入方无需调整。

## [6.6.0] - 发布说明



开屏图片按展示区域适配。留白较大时完整显示图片，并用同图模糊背景填充留白。

CocoaPods 用户请将 Podfile 中的旧版本声明替换为 `pod 'YTIFLYADLib', :podspec => 'https://download-adsdk.voiceads.cn/ios_sdk/6.6.0/yt/YTIFLYADLib.podspec'`，再运行 `pod install`。

## [6.5.5] - 发布说明



更新 CocoaPods、SwiftPM 和手动接入示例。

## [6.5.4] - 发布说明

更新接入示例。

## [6.5.3] - 发布说明

优化开屏返回和广告加载。

## [6.5.3-beta.1] - 预发布候选

此预发布版仅供接入测试。优化开屏返回和广告加载。

## [6.5.2] - 发布说明

优化广告展示和交互体验。

## [6.5.1] - 发布说明

完善资源配置，更新 CocoaPods、SwiftPM 和手动接入示例。

## [6.5.0] - 更新说明

该版安装步骤见[同版接入说明](https://github.com/LJMcarryu/YTIFLYADLib_iOS/blob/6.5.0/README.md)。

## [6.4.6] - TOS 分发

调整 SDK 下载分发，安装入口保持不变。

下载文件与校验值见[版本下载记录](https://download-adsdk.voiceads.cn/ios_sdk/6.4.6/yt/release-record.json)。

## [6.4.4] - 发布说明

<a id="644---发布工程优化"></a>

<a id="变更"></a>

优化 SDK 分发。公开 API、广告形式和最低系统要求保持不变。

## [6.4.2] - 发布说明

<a id="642---冻结与发布记录"></a>

更新 SDK 分发。

## [6.4.1] - 发布说明

<a id="641---发布工程优化"></a>

<a id="变更-1"></a>
<a id="变更-2"></a>

优化 SDK 分发。

## [6.4.0] - 发布说明

<a id="640-冻结与发布记录"></a>

<a id="变更-3"></a>

优化多窗口场景下的广告展示与页面返回。

开屏 `customWindow` 须与宿主页面处于同一 Scene，并保持可见、尺寸有效。

## 6.3.5

优化广告加载、展示及视频播放。

## 6.3.1（2026-09-01）

优化广告加载与诊断信息。

## 6.3.0（2026-08-25）

更新 SDK，继续支持开屏、插屏及图片和视频素材。

## 6.2.4（2026-08-17）

更新版本分发。

## 6.2.3

首次提供 YT 独立 SDK，支持开屏、插屏及图片和视频素材，最低支持 iOS 11.0。

提供 CocoaPods、SwiftPM 与手动接入；模块名为 `YTIFLYADLib`，类型和方法分别使用 `YTIFLY*`、`ytifly_*` 前缀。
