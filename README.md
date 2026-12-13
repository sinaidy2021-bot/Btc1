# BTC Bias

比特币日线偏向分析。六个因子加权打分，蒙特卡洛给方向概率与价格锥，附一年回测。SwiftUI + Swift Charts，无第三方依赖。

## 构建

需要 macOS + Xcode 15 以上，或直接推 GitHub 跑流水线。

本地：

    brew install xcodegen
    xcodegen generate
    open BTCBias.xcodeproj

GitHub：推到 main 或手动触发 `build-ipa` workflow，产物在 Actions 的 artifact 里，是无签名 ipa。

## 装到设备

无签名 ipa 不能直接安装，需要重签：

- Sideloadly / AltStore：用你自己的 Apple ID 签名，免费账号 7 天过期，需要每 7 天重签
- 付费开发者账号：可自签一年
- TrollStore（仅部分 iOS 版本）：免签直接装

## 结构

- `Sources/Engine.swift` 评分、蒙特卡洛、回测
- `Sources/Indicators.swift` 指标数学
- `Sources/MarketData.swift` 数据源，Binance → CoinGecko → 内置样本三级回退
- `Sources/ContentView.swift` 界面
- `Sources/Charts.swift` 图表

## 局限

规则化加权，不含链上、资金费率、宏观。单一样本内回测，无滑点与手续费。不构成投资建议。
