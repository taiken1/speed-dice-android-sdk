# 极速骰子 Android SDK v0.1.0

Android arm64-v8a，minSdk 26。可选 Maven 或本地 AAR。

核心包已包含极速骰子和公共资源。只用内置资源时无需热更新库。登录、场景和大厅地址由宿主提供。

本版供独立接入。已有同名 SDK 的应用请勿重复引入或直接替换线上核心库。

[接入文档](https://taiken1.github.io/speed-dice-android-docs/)

## 下载和 SHA-256

- [game-sdk-0.1.0.aar](https://github.com/taiken1/speed-dice-android-sdk/releases/download/v0.1.0/game-sdk-0.1.0.aar)
  `269e857837e6df79e7687d3af893651d416d2c497ec20661603d013bcc483eae`
- [game-sdk-hotupdate-0.1.0.aar](https://github.com/taiken1/speed-dice-android-sdk/releases/download/v0.1.0/game-sdk-hotupdate-0.1.0.aar)
  `39e74263e5f7451f2e64316168c5957c69b68434b733bbe2e6aa099632e52025`

## Maven

在已有的 repositories 中添加下方地址。

```kotlin
maven {
    url = uri("https://raw.githubusercontent.com/taiken1/speed-dice-android-sdk/main/repository")
    content { includeGroup("io.github.taiken1.speeddice") }
}
```

在 App 模块中添加依赖。

```kotlin
implementation("io.github.taiken1.speeddice:game-sdk:0.1.0")
```
