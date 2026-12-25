# IPO, PLEASE · 请出示资金证明 · 安卓版（非官方版本。）

把网页版《IPO, PLEASE · 请出示资金证明》打包成安卓 App：横屏全屏、存档用 localStorage、**完全离线可玩**，不请求网络。

实现方式是一个 Activity 套 WebView：游戏文件整套放进 `assets/`，启动时加载 `file:///android_asset/index.html`，所以不用改游戏代码，也没有任何原生 UI 或网络请求。

- **直接下载安装**：[`IPO-PLEASE-1.0-debug.apk`](IPO-PLEASE-1.0-debug.apk)（576 KB，debug 签名）
- **包名** `com.ipoplease.game` · **版本** 1.0 (versionCode 1)
- **支持** Android 7.0+（minSdk 24），targetSdk 34

## 安装

1. 把 APK 下到手机（或 `adb install -r IPO-PLEASE-1.0-debug.apk`）
2. 首次安装需允许「安装未知来源应用」
3. debug 签名的包不能覆盖安装应用商店版本，两者包名相同记得先卸载

## 构建 APK

1. **Android Studio**：打开本文件夹 → 等 Gradle 同步 → Build > Build APK(s)。
   产物：`app/build/outputs/apk/debug/app-debug.apk`
2. **命令行**（装好 JDK 17 + Android SDK 34）：`gradle assembleDebug`

上架应用商店需要用自己的密钥签名 release 包，记得把 `.jks` / `local.properties` 排除在版本库外（`.gitignore` 已配置）。

## 实现说明

| 路径 | 内容 |
|---|---|
| `app/src/main/java/com/ipoplease/game/MainActivity.java` | 单 Activity + WebView：开 JS、开 DOM Storage（存档）、放开音效自动播放、沉浸式全屏、`onPause` 时暂停计时器 |
| `app/src/main/assets/` | 网页版游戏全部文件，`file:///android_asset/index.html` 加载 |
| `IPO-PLEASE-1.0-debug.apk` | 已打好的成品包，装机即玩 |

改了游戏逻辑或素材，直接替换 `app/src/main/assets/` 里的文件重新打包即可，Java 侧不用动。

## 致谢与许可

游戏原作 **《IPO, PLEASE · 请出示资金证明》** 作者 ctnyanya，仓库 <https://github.com/ipo-please/ipo-please.github.io>，在线版 <https://ipo-please.github.io>，MIT License（见 `app/src/main/assets/LICENSE`）。本仓库只是它的安卓 WebView 封装，游戏内容版权归原作者。
