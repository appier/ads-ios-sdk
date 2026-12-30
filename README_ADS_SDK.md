# AppierAds

## Requirements

- iOS 13.0+
- [Aistra](https://github.com/appier/ads-aistra-ios), Appier's device-signal
  SDK. AppierAds links it but does not contain it, so your app must ship both
  frameworks. Swift Package Manager does this for you.

## Installation

### Swift Package Manager

In Xcode: **File ▸ Add Package Dependencies…** and enter

```
https://github.com/appier/ads-ios-sdk
```

or add it to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/appier/ads-ios-sdk", from: "2.3.0")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "AppierAds", package: "ads-ios-sdk")
        ]
    )
]
```

Swift Package Manager resolves Aistra 2.2.0 automatically for AppierAds 2.3.0.

### Direct download (manual)

1. Download `AppierAdsFramework.zip` from the
   [latest release](https://github.com/appier/ads-ios-sdk/releases) and unzip it.
2. Download `AistraFramework.zip` from the
   [Aistra 2.2.0 release](https://github.com/appier/ads-aistra-ios/releases/tag/2.2.0)
   for AppierAds 2.3.0 and unzip it.
3. Drag `AppierAds.xcframework` and `Aistra.xcframework` into your target's
   **Frameworks, Libraries, and Embedded Content** with **Embed & Sign**.

### Moving from CocoaPods

New versions are no longer published to CocoaPods. Versions already published
there still install. To move, remove `pod 'AppierAds'` (and `pod 'AppierAistra'`
if you list it) from your `Podfile`, run `pod install`, then add the package as
above. `import AppierAds` does not change.

## Author

Appier Inc., appier-ssp-dev@appier.com

## License

AppierAds is available under the MIT license. See the LICENSE file for more info.

## Documentation

Website: https://www.appier.com
