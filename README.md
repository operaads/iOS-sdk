# ⚠️ 重要通知：CocoaPods 集成方式变更（自 2.16.1 起）

## 发生了什么

CocoaPods 官方公共仓库 **Trunk 已于 2026-12-02 起永久转为只读**，不再接受任何新 pod 或已有 pod 的新版本（详见 [CocoaPods 官方公告](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)）。因此：

- **OpAdxSdk 在 CocoaPods Trunk 上的最后一个版本为 `2.16.0`**，从 `2.16.1` 起无法再通过 `pod 'OpAdxSdk', 'x.y.z'` 的方式直接安装。
- 已发布到 Trunk 的历史版本（≤ 2.16.0）**不受影响**，仍可照常安装。
- CocoaPods 工具本身并未被禁用，`pod install` 依然可用，只是新版本需要改为 **git 引用**的方式获取。

## CocoaPods 用户：如何使用 2.16.1 及以后版本

在 `Podfile` 中将版本号写法改为 git 地址 + tag：

```ruby
target 'YourAppTarget' do
  use_frameworks!

  # 改动前（2.16.0 及以前，从 Trunk 获取）：
  # pod 'OpAdxSdk', '~> 2.16.0'

  # 改动后（2.16.1 及以后，从 GitHub 获取）：
  pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'
end
```

然后执行 `pod install`（如果之前安装过，可执行 `pod update OpAdxSdk`）。

注意事项：

- git 引用**不支持 `~>` 等版本范围**，每次升级需手动修改 `:tag` 为新版本号（tag 列表见 [GitHub Tags](https://github.com/operaads/iOS-sdk/tags)）。
- 如果同时使用 Opera Ads 聚合适配器（AppLovin MAX / AdMob / LevelPlay / TopOn / TradPlus），适配器也需改为 git 引用，并且 **`OpAdxSdk` 必须在 Podfile 中显式以 git 方式声明**，CocoaPods 才能解析适配器对 `OpAdxSdk 2.16.1` 的依赖。具体写法见各适配器仓库的 README。

## 未来方向：转向 Swift Package Manager

由于 CocoaPods 生态已停止更新，**我们推荐所有新接入以及有条件迁移的项目改用 [Swift Package Manager](#swift-package-manager-推荐)**：

- SPM 支持语义化版本范围（如 `from: "2.16.1"`），可自动获取兼容的新版本。
- 后续版本会优先保证 SPM 的可用性；CocoaPods git 引用方式在过渡期内继续维护。
- Opera Ads 聚合适配器（AppLovin MAX / AdMob / LevelPlay / TopOn / TradPlus）自 `2.16.1.0` 起同样支持 SPM。由于 SPM 只支持三段式版本号，适配器的 SPM 版本按 `A.B.(C×100+D)` 映射（例如 `2.16.1.0` 对应 `2.16.100`；LevelPlay 适配器从 `2.16.1.1` 开始支持，对应 `2.16.101`），添加适配器后 OpAdxSdk 会作为依赖自动引入，具体见各适配器仓库的 README。

迁移步骤：从 `Podfile` 中移除 `pod 'OpAdxSdk'` 并执行 `pod install`，然后按下方 [Swift Package Manager](#swift-package-manager-推荐) 章节在 Xcode 中添加 `https://github.com/operaads/iOS-sdk` 即可，代码中的 `import OpAdxSdk` / `#import <OpAdxSdk/OpAdxSdk.h>` 无需修改。

---

# OpAdxSdk iOS Change Log

(2.16.1) - 本次更新修正曝光可见性判定并对齐 Android 端、全屏广告改为从最顶层控制器展示以减少展示失败、MRAID 新增屏蔽 HTTP 内容开关且二段式 expand 内容仅接受 HTTPS、对齐原生广告素材校验与上报内容，同时修复初始化耗时上报不准确等问题。

(2.16.0) - 本次更新优化多窗口与分屏环境下的广告尺寸计算、支持落地页以 SFSafariViewController 方式打开并提升点击追踪可靠性、新增 iOS 15 以上 WebP 图片支持，同时修复原生广告图标显示异常、Banner 广告 MRAID 资源重复加载及首次点击后状态残留导致点击无响应等问题。

(2.15.0) - 本次更新支持原生广告投放至 Banner 与全屏广告位、新增 contentUrl 内容定向参数并引入连接预热加速素材加载，同时收紧竞价素材类型校验并完善渲染异常上报

(2.14.0) - 本次更新完成 OMID 合规认证续期、补全 OpenRTB 竞价字段并上报 ATT 授权状态，同时修复全屏广告时序、音量事件与原生广告素材校验等问题。

(2.12.1) - 修复数据上报的线程安全崩溃；优化主线程阻塞，降低ANR风险

(2.12.0) - 原生广告支持视频素材和客户端竞价（C2S）；优化渲染性能，修复初始化崩溃与展示事件上报问题

(2.11.2) - 新增TradPlus和LevelPlay聚合适配器，优化广告渲染延迟

(2.11.1) - 支持Swift Package Manager集成，解决潜在的线程安全问题

(2.9.1) - 修复admReady回调未触发问题，修复SSV签名验证错误

(2.9.0) - 支持更多DSP平台,优化曝光上报机制,性能提升

(2.8.3) - 使用xcode(16.2)编译,提高兼容性

(2.8.2) - 解决bundleId问题

(2.8.1) - 支持Client Bidding (C2S/S2S),优化

(2.5.1) - 支持AppOpen和RewardedInterstitial格式

(2.2.18) - native分离数据和视图 不再强持有OpAdxMediaView

(2.2.17) - 解决了可能导致崩溃的问题(schedulexxx),优化了上报队列的内存操作

(2.2.16) - 更新上传参数manufacturer为make、AppExt增加bundleIdentifier

(2.2.15) - 更新native上报,更新获取广告上传参数

(2.2.14) - 默认打开clickableView交互

(2.2.13) - 更准确区分广告页面自动跳转和用户点击

(2.2.12) - fix激励回调

(2.2.10) - 支持最低版本降至iOS13

(2.2.9)  - 适配Topon Adapter

(2.2.6)  - 迁移至https://github.com/operaads/iOS-sdk

(2.2.5)  - 由动态库转为静态库，只需要pod集成，不需要额外设置embed

---

# OpAdxSdk iOS Integration Guide

OpAdxSdk 是一个高性能的 iOS 移动广告 SDK，支持 Banner、插屏、激励视频、原生广告、开屏广告等多种格式，支持 Waterfall、C2S Bidding、S2S Bidding 三种竞价模式。

## Requirements

  * **iOS 13+**
  * **Xcode 16.2+**
  * **Swift 5.0+**
  * **CocoaPods** 或 **Swift Package Manager**

## 主要特性

- **多种广告格式**：Banner、Interstitial、Rewarded、Rewarded Interstitial、Native、App Open
- **三种竞价模式**：Waterfall、C2S Bidding、S2S Bidding
- **双语言支持**：完整的 Swift 和 Objective-C API
- **聚合平台支持**：AdMob、AppLovin MAX、TopOn、TradPlus、LevelPlay

---
## 回调处理模式 (Event Handling)

OpAdxSdk 根据语言特性提供了两种不同的事件回调方式：

* **Objective-C**: 使用标准的 **Delegate (代理)** 模式。你需要遵守相应的协议（如 `OpAdxBannerAdDelegate`）并实现代理方法。
* **Swift**: 使用 **Listener (监听器)** 模式。通过创建 Listener 实现类（如 `OpAdxBannerAdListenerImp`），你可以直接使用闭包 (Closures) 来处理回调，代码更加紧凑。

---
## Installation

### Swift Package Manager (推荐)

在 Xcode 中添加 Swift Package 依赖：

1. 打开 Xcode，选择 **File > Add Package Dependencies...**
2. 输入仓库地址：
   ```
   https://github.com/operaads/iOS-sdk
   ```
3. 选择版本规则（建议 **Up to Next Major Version**，当前版本 `2.16.1`）
4. 点击 **Add Package**，选择 `OpAdxSdk` target 并添加到你的项目

或者在 `Package.swift` 中手动添加依赖：

```swift
dependencies: [
    .package(url: "https://github.com/operaads/iOS-sdk", from: "2.16.1")
]
```

然后在 target 的 dependencies 中添加：

```swift
.target(
    name: "YourApp",
    dependencies: [
        .product(name: "OpAdxSdk", package: "iOS-sdk")
    ]
)
```

### CocoaPods

> CocoaPods Trunk 已于 2026-12-02 转为只读，2.16.1 起请使用 git 引用方式，详见文档顶部的“重要通知”。

在你的 `Podfile` 中添加以下依赖：

```ruby
target 'YourAppTarget' do
  use_frameworks!
  pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'
end
```

如需继续使用 Trunk 上的最后一个版本，可写为 `pod 'OpAdxSdk', '2.16.0'`。

然后运行：

```bash
pod install
```

### 手动集成

从 [GitHub Releases](https://github.com/operaads/iOS-sdk/releases) 下载 `OpAdxSdk.xcframework` 并添加到项目中。

> **注意**: OpAdxSdk(2.2.5)版本以后,库由动态库转为静态库，不再需要额外设置 Embed & Sign。

---

## SKAdNetwork 配置

在 `Info.plist` 中添加 Opera 的 `SKAdNetworkIdentifier`，以支持广告归因：

```xml
<key>SKAdNetworkItems</key>
<array>
    <dict>
        <key>SKAdNetworkIdentifier</key>
        <string>a2p9lx4jpn.skadnetwork</string>
    </dict>
</array>
```

> **注意**: 如果已集成其他广告网络，将 Opera 的标识符添加到现有的 `SKAdNetworkItems` 数组中即可。未配置此项将导致 SKAdNetwork 归因无法生效。

---

## 测试配置

### 测试 Application ID

```
pub13423013211200/ep13423013211584/app14170937163904
```

### 测试 Bundle ID (iOS App ID)

```
1444253128
```

### 测试 Placement ID

| 广告格式 | Placement ID |
|---------|--------------|
| Native | `s14198263063424` |
| Banner | `s14170965187264` |
| Banner Video | `s14198605602880` |
| Interstitial | `s14198264979520` |
| Interstitial Video | `s14198603681728` |
| Rewarded | `s14198592226752` |
| Rewarded Interstitial | `s14496445187904` |
| App Open | `s14496438551808` |

---

# Objective-C Integration Guide

## Initialization

在 `AppDelegate.m` 中初始化 SDK。你需要提供 `Application ID` 和 `iOS App ID`。

> **注意**: 在 Objective-C 工程中使用 `#import <OpAdxSdk/OpAdxSdk.h>` 引入 SDK。

```objective-c
#import "AppDelegate.h"
#import <OpAdxSdk/OpAdxSdk.h>

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // 配置初始化参数
    NSString *applicationId = @"YOUR_APPLICATION_ID";
    NSString *iOSAppId = @"YOUR_IOS_APP_ID";

    OpAdxSdkInitConfig *config = [OpAdxSdkInitConfig createWithApplicationId:applicationId
                                                                     iOSAppId:iOSAppId
                                                                publisherName:nil];

    // (可选) 设置测试模式
    //config.useTestAd = YES;

    // 初始化 SDK
    [OpAdxSDK initializeWithConfig:config
                         onSuccess:^{
        NSLog(@"Opera Ads SDK initialized successfully");
    }
                           onError:^(NSError *error) {
        NSLog(@"SDK initialization failed: %@", error.localizedDescription);
    }];

    return YES;
}
```

-----

## Ad Formats

### 1\. Banner Ad (横幅广告)

Banner 广告通常显示在应用界面的顶部或底部。

**支持的尺寸：**

| 尺寸名称 | 尺寸 (宽x高) | 创建方法 |
|---------|-------------|---------|
| Standard Banner | 320x50 | `createStandardBanner()` |
| Medium Rectangle | 300x250 | `createMediumRectangle()` |
| Leaderboard | 728x90 | `createLeaderboard()` |
| Smart Banner | 自适应 | `createSmartBanner()` |

**加载与展示:**

```objective-c
#import <OpAdxSdk/OpAdxSdk.h>

@interface ViewController () <OpAdxBannerAdDelegate>
@property (nonatomic, strong) OpAdxBannerAdBridge *bannerAdView;
@end

@implementation ViewController

- (void)loadBannerAd {
    // 1. 初始化 Banner 广告对象
    // OpAdxAdSize.BANNER_MREC 或其他尺寸
    self.bannerAdView = [[OpAdxBannerAdBridge alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID"
                                                                  adSize:OpAdxAdSize.BANNER_MREC];

    // 2. 设置代理和视图控制器提供者
    self.bannerAdView.delegate = self;

    // 3. 加载广告
    [self.bannerAdView loadAd];
}

// 4. 在加载成功后展示
- (void)bannerAdDidLoad:(OpAdxBannerAdBridge *)bannerAd {
    // 检查广告有效性 (可选)
    if (self.bannerAdView.isAdInvalidated) { return; }

    UIView *adView = self.bannerAdView;
    adView.translatesAutoresizingMaskIntoConstraints = NO;
    [self.view addSubview:adView];

    // 添加布局约束 (示例: 居中显示)
    [NSLayoutConstraint activateConstraints:@[
        [adView.centerXAnchor constraintEqualToAnchor:self.view.centerXAnchor],
        [adView.centerYAnchor constraintEqualToAnchor:self.view.centerYAnchor],
        [adView.widthAnchor constraintEqualToConstant:300], // 根据 AdSize 调整
        [adView.heightAnchor constraintEqualToConstant:250]
    ]];
}
@end
```

### 2\. Interstitial Ad (插屏广告)

插屏广告是覆盖全屏的广告形式，通常在应用流程的自然停顿点展示。

```objective-c
#import <OpAdxSdk/OpAdxSdk.h>

@interface ViewController () <OpAdxInterstitialAdDelegate>
@property (nonatomic, strong) OpAdxInterstitialAdBridge *interstitialAd;
@end

@implementation ViewController

- (void)loadInterstitialAd {
    // 1. 初始化并加载
    self.interstitialAd = [[OpAdxInterstitialAdBridge alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID"];
    self.interstitialAd.delegate = self;
    [self.interstitialAd loadAd];
}

- (void)showInterstitialAd {
    // 2. 检查广告是否有效并展示
    if (self.interstitialAd && [self.interstitialAd isAdValid]) {
        [self.interstitialAd showAdFrom:self];
    }
}

#pragma mark - Delegate
- (void)interstitialAdDidLoad:(OpAdxInterstitialAdBridge *)interstitialAd {
    NSLog(@"插屏广告加载成功");
    // 此时可以调用 showInterstitialAd
}

- (void)interstitialAdDidClose:(OpAdxInterstitialAdBridge *)interstitialAd {
    // 广告关闭后清理资源
    self.interstitialAd = nil;
}
@end
```

### 3\. Rewarded Video Ad (激励视频广告)

激励视频广告允许用户通过观看视频换取应用内奖励。

```objective-c
#import <OpAdxSdk/OpAdxSdk.h>

@interface ViewController () <OpAdxRewardedAdDelegate>
@property (nonatomic, strong) OpAdxRewardedAdBridge *rewardedAd;
@end

@implementation ViewController

- (void)loadRewardedAd {
    // 1. 初始化并加载
    self.rewardedAd = [[OpAdxRewardedAdBridge alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID"];
    self.rewardedAd.delegate = self;
    [self.rewardedAd loadAd];
}

- (void)showRewardedAd {
    // 2. 展示广告
    if (self.rewardedAd && [self.rewardedAd isAdValid]) {
        [self.rewardedAd showAdFrom:self];
    }
}

#pragma mark - Delegate
- (void)rewardedAd:(OpAdxRewardedAdBridge *)rewardedAd didRewardUserWithItem:(OpAdxRewardItem *)rewardItem {
    // 3. 发放奖励
    NSLog(@"奖励类型: %@, 数量: %ld", rewardItem.type, (long)rewardItem.amount);
}

- (void)rewardedAdDidClose:(OpAdxRewardedAdBridge *)rewardedAd {
    self.rewardedAd = nil;
}
@end
```

### 4\. Native Ad (原生广告)

原生广告允许你自定义广告的 UI 布局，使其与应用外观完美融合。

**关键步骤：**

1.  创建自定义 View (`OpAdxNativeAdView`) 布局 UI 元素。
2.  加载广告数据。
3.  使用 `OpAdxNativeAdRootView` 和 `OpAdxInteractionViews` 注册交互。

<!-- end list -->

```objective-c
#import <OpAdxSdk/OpAdxSdk.h>
#import "OpAdxNativeAdView.h" // 你的自定义广告视图类

@interface ViewController () <OpAdxNativeAdDelegate>
@property (nonatomic, strong) OpAdxNativeAdBridge *nativeAd;
@end

@implementation ViewController

- (void)loadNativeAd {
    self.nativeAd = [[OpAdxNativeAdBridge alloc] initWithPlacementId:@"YOUR_PLACEMENT_ID"
                                                         auctionType:AdAuctionTypeRegular];
    self.nativeAd.delegate = self;
    [self.nativeAd loadAd];
}

- (void)nativeAdDidLoad:(OpAdxNativeAdBridge *)nativeAd {
    // 1. 配置自定义视图的数据
    OpAdxNativeAdView *adView = [[OpAdxNativeAdView alloc] initWithFrame:CGRectMake(0, 0, 300, 250)];
    [adView configureWithNativeAd:nativeAd]; // 设置 Title, Body, Icon 等

    // 2. 添加到父视图
    [self.view addSubview:adView];

    // 3. 注册视图以处理交互 (点击、展示统计) 并设置广告选择图标位置
    // 必须使用 OpAdxNativeAdRootView 包裹你的自定义 View
    OpAdxNativeAdRootView *rootView = [[OpAdxNativeAdRootView alloc] initWithRoot:adView];

    // 获取交互组件 (Title, Icon, CTA Button, MediaView 等)
    [self.nativeAd registerViewForInteractionWithRootView:rootView
                                        interactionViews:adView.interactionViews
                                          viewController:self
                                          clickableViews:nil
                                        adChoicePosition:AdChoicePositionTopRight];
}
@end
```

## Resource Management (OC)

建议在 `ViewController` 销毁或不再需要广告时，手动调用 `destroy` 方法以释放资源，特别是对于包含视频内容的广告。

```objective-c
- (void)dealloc {
    [self.bannerAdView destroy];
    [self.nativeAd destroy];
    self.bannerAdView = nil;
    self.nativeAd = nil;
}
```

---
# Swift Integration Guide

## Initialization

在应用启动时初始化 SDK。你需要提供 `Application ID` 和 `iOS App ID`。

```swift
import OpAdxSdk

func initializeSDK() {
    // 1. 创建配置对象
    let config = OpAdxSdkInitConfig.create(
        applicationId: "YOUR_APPLICATION_ID",
        iOSAppId: "YOUR_IOS_APP_ID"
    )

    // (可选) 设置测试模式
    // config.useTestAd = true

    // 2. 初始化 SDK
    OpAdxSDK.initialize(
        withConfig: config,
        onSuccess: {
            print("Opera Ads SDK initialized successfully")
        },
        onError: { error in
            print("SDK initialization failed: \(error.localizedDescription)")
        }
    )
}
```

-----

## Ad Formats

### 1\. Banner Ad (横幅广告)

Banner 广告通常显示在应用界面的顶部或底部。

**加载与展示:**

```swift
import OpAdxSdk

class BannerViewController: UIViewController {

    var bannerAdView: OpAdxBannerAdView?

    func loadBannerAd() {
        // 1. 初始化 Banner View
        bannerAdView = OpAdxBannerAdView()

        // 2. 配置参数
        bannerAdView?.setPlacementId("YOUR_PLACEMENT_ID")
        bannerAdView?.setAdSize(.BANNER_MREC) // 设置尺寸

        // 3. 创建监听器并加载
        let listener = OpAdxBannerAdListenerImp(
            onAdLoaded: { [weak self] bannerAdInfo in
                print("Banner Loaded")
                self?.showBanner()
            },
            onAdFailedToLoad: { error in
                print("Failed to load: \(error.message)")
            },
            onAdImpression: {
                print("Impression recorded")
            },
            onAdClicked: {
                print("Ad Clicked")
            }
        )

        bannerAdView?.loadAd(listener: listener)
    }

    func showBanner() {
        guard let bannerView = bannerAdView else { return }

        // 添加到视图层级并设置约束
        view.addSubview(bannerView)
        bannerView.translatesAutoresizingMaskIntoConstraints = false

        NSLayoutConstraint.activate([
            bannerView.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            bannerView.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor),
            bannerView.widthAnchor.constraint(equalToConstant: 300),
            bannerView.heightAnchor.constraint(equalToConstant: 250)
        ])
    }

    // MARK: - Lifecycle Management
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        bannerAdView?.pause()
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        bannerAdView?.resume()
    }

    deinit {
        bannerAdView?.destroy()
    }
}
```

### 2\. Interstitial Ad (插屏广告)

插屏广告是覆盖全屏的广告形式，通常在应用流程的自然停顿点展示。

```swift
import OpAdxSdk

class InterstitialViewController: UIViewController {

    var interstitialAd: OpAdxInterstitialAd?

    func loadInterstitialAd() {
        let placementId = "YOUR_PLACEMENT_ID"
        interstitialAd = OpAdxInterstitialAd(placementId: placementId)

        // 1. 加载广告
        let loadListener = OpAdxInterstitialAdLoadListenerImp(
            onAdLoaded: { ad in
                print("Interstitial Loaded")
                // 此时可以启用展示按钮
            },
            onAdFailedToLoad: { error in
                print("Failed to load: \(error.message)")
            }
        )

        interstitialAd?.load(placementId: placementId, listener: loadListener)
    }

    func showInterstitialAd() {
        guard let ad = interstitialAd, !ad.isAdInvalidated() else { return }

        // 2. 展示广告并监听交互
        let interactionListener = OpAdxInterstitialAdInteractionListenerImp(
            onAdClicked: { print("Clicked") },
            onAdDisplayed: { print("Displayed") },
            onAdDismissed: { [weak self] in
                print("Dismissed")
                // 销毁广告
                self?.interstitialAd?.destroy()
                self?.interstitialAd = nil
            },
            onAdFailedToShow: { error in print("Show failed: \(error.message)") }
        )

        ad.show(on: self, listener: interactionListener)
    }
}
```

### 3\. Rewarded Video Ad (激励视频广告)

激励视频广告允许用户通过观看视频换取应用内奖励。

```swift
import OpAdxSdk

class RewardedViewController: UIViewController {

    var rewardedAd: OpAdxRewardedAd?

    func loadRewardedAd() {
        let placementId = "YOUR_PLACEMENT_ID"
        rewardedAd = OpAdxRewardedAd(placementId: placementId)

        // 1. 加载广告
        let loadListener = OpAdxRewardedAdLoadListenerImp(
            onAdLoaded: { ad in
                print("Rewarded Ad Loaded")
            },
            onAdFailedToLoad: { error in
                print("Failed: \(error.message)")
            }
        )

        rewardedAd?.load(placementId: placementId, listener: loadListener)
    }

    func showRewardedAd() {
        guard let ad = rewardedAd, !ad.isAdInvalidated() else { return }

        // 2. 展示广告
        let interactionListener = OpAdxRewardedAdInteractionListenerImp(
            onAdClicked: { print("Clicked") },
            onAdDisplayed: { print("Displayed") },
            onAdDismissed: { [weak self] in
                self?.rewardedAd?.destroy()
                self?.rewardedAd = nil
            },
            onAdFailedToShow: { error in print("Show failed") },
            onUserRewarded: { reward in
                // 3. 发放奖励
                print("User rewarded: \(reward.amount) \(reward.type)")
            }
        )

        ad.show(on: self, listener: interactionListener)
    }
}
```

### 4\. Native Ad (原生广告)

原生广告允许你自定义广告的 UI 布局，使其与应用外观完美融合。

**关键步骤：**

1.  创建自定义 View (`OpAdxNativeAdView`) 并布局 UI 元素（Title, Icon, MediaView 等）。
2.  加载广告数据。
3.  注册交互视图以启用点击和曝光统计。

<!-- end list -->

```swift
import OpAdxSdk

class NativeViewController: UIViewController {

    var nativeAd: OpAdxNativeAd?

    func loadNativeAd() {
        nativeAd = OpAdxNativeAd(
            placementId: "YOUR_PLACEMENT_ID",
            auctionType: .regular
        )

        let listener = OpAdxNativeAdListenerImp(
            onAdLoaded: { [weak self] ad in
                if let nativeAd = ad as? OpAdxNativeAd {
                    self?.showNativeAd(nativeAd)
                }
            },
            onAdFailedToLoad: { error in
                print("Failed: \(error.message)")
            },
            onAdImpression: { print("Impression") },
            onAdClicked: { print("Clicked") }
        )

        nativeAd?.loadAd(listener: listener)
    }

    func showNativeAd(_ ad: OpAdxNativeAd) {
        // 1. 创建并配置自定义视图 (OpAdxNativeAdView 是用户自定义的 UIView 子类)
        let nativeAdView = OpAdxNativeAdView(frame: CGRect(x: 0, y: 0, width: 300, height: 400))
        nativeAdView.configure(with: ad) // 填充 Title, Body 等数据

        view.addSubview(nativeAdView)
        // ... 设置 nativeAdView 的布局约束 ...

        // 2. 注册交互并设置广告隐私图标位置
        // OpAdxNativeAdRootView 是 SDK 提供的容器，interactionViews 包含了可点击的视图集合
        let rootView = OpAdxNativeAdRootView(root: nativeAdView)
        ad.registerInteractionViews(
            container: rootView,
            interactionViews: nativeAdView.interactionViews,
            adChoicePosition: .topRight
        )
    }

    deinit {
        nativeAd?.destroy()
    }
}
```

## Resource Management (Swift)

建议在 `ViewController` 销毁或不再需要广告时，手动调用 `destroy` 方法以释放资源，特别是对于包含视频内容的广告。

```swift
func destroyAd() {
    interstitialAd?.destroy()
    interstitialAd = nil

    rewardedAd?.destroy()
    rewardedAd = nil

    bannerAdView?.destroy()
    bannerAdView = nil

    nativeAd?.destroy()
    nativeAd = nil
}
```

---

# Bidding Support (竞价支持)

## Waterfall (瀑布流)

```swift
let ad = OpAdxInterstitialAd(
    placementId: "YOUR_PLACEMENT_ID",
    auctionType: .regular
)
ad.load(placementId: "YOUR_PLACEMENT_ID", listener: loadListener)
```

## C2S Bidding (客户端竞价)

```swift
// 1. 加载 C2S 广告
let ad = OpAdxInterstitialAd(
    placementId: "YOUR_PLACEMENT_ID",
    auctionType: .clientBidding
)
ad.loadC2SBid(placementId: "YOUR_PLACEMENT_ID", listener: listener)

// 2. 获取 eCPM 并参与竞价
if let bid = ad.getBid() {
    let ecpm = bid.getEcpm()  // USD

    // 3. 回传竞价结果
    if wonAuction {
        bid.notifyWin(secondPrice: 0.015, bidderName: "Opera Ads")
        ad.show(on: viewController, listener: listener)
    } else {
        bid.notifyLose(
            lossReason: .lowerThanHighestPrice,
            winnerPrice: 0.020,
            winnerBidder: "AdMob"
        )
    }
}
```

## S2S Bidding (服务端竞价)

```swift
// 1. 获取 Bid Token
let request = BidTokenRequest.Builder(adMediation: .admob)
    .placementId("YOUR_PLACEMENT_ID")
    .adFormat(.interstitial)
    .build()

OpAdxSDK.getBidToken(request, callback: callback)

// 2. 使用 bidResponse 加载
let ad = OpAdxInterstitialAd(
    placementId: "YOUR_PLACEMENT_ID",
    auctionType: .serverBidding
)
ad.loadRtb(placementId: "YOUR_PLACEMENT_ID", bidResponse: response, listener: listener)
```

---

# Debug Logging (调试日志)

```swift
// 启用 Debug 日志 (建议仅在开发环境)
OpAdxLogger.logLevel = .debug
```

**Objective-C:**
```objective-c
OpAdxLogger.logLevel = OpAdxLogLevelDebug;
```

**日志级别：**

| 级别 | 说明 | 适用场景 |
|------|------|---------|
| `.verbose` | 最详细 (包含网络请求详情) | 深度调试 |
| `.debug` | 调试信息 | 开发环境 |
| `.info` | 一般信息 (默认) | - |
| `.warning` | 警告 | - |
| `.error` | 仅错误 | 生产环境 |
| `.none` | 禁用日志 | - |

**生产环境建议：**
```swift
#if DEBUG
    OpAdxLogger.logLevel = .debug
#else
    OpAdxLogger.logLevel = .error
#endif
```

---

# Common Errors (常见错误)

### NO_FILL (错误码 5)

**原因**：Banner 尺寸与 Placement 配置不匹配

**解决**：确保使用 Placement ID 配置的广告尺寸

```swift
// 根据 Placement 配置选择正确尺寸
let banner = OpAdxBannerAdView()
banner.setPlacementId("YOUR_PLACEMENT_ID")
banner.setAdSize(.MEDIUM_RECTANGLE)  // 或 .BANNER, .LEADERBOARD 等
```

### SHOW_AD_INVALIDATED (错误码 103)

**原因**：广告已展示过或调用了 `notifyLose()`

**解决**：重新加载新广告

```swift
if !ad.isAdInvalidated() {
    ad.show(on: viewController, listener: listener)
} else {
    ad.load(placementId: placementId, listener: listener)
}
```

### CDN HTTP/2 错误（pod install 失败）

**现象**：执行 `pod install` 时报错

```
[!] CDN: trunk URL couldn't be downloaded: https://cdn.cocoapods.org/Specs/.../OpAdxSdk.podspec.json
Response: Error in the HTTP2 framing layer
```

**原因**：CocoaPods CDN 的 HTTP/2 传输层问题，与 Podspec 本身无关。直接用 `curl` 访问同一个 URL 通常能正常返回 200。

**解决**：禁用 HTTP/2 后重试

```bash
COCOAPODS_DISABLE_HTTP2=1 pod install
```

---

## License

OpAdxSdk is available under the Commercial license.

## Author

Opera, chenl@opera.com
