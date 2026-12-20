# IPO, PLEASE · 安卓版（WebView 封装）

把网页版《IPO, PLEASE · 请出示资金证明》打包成安卓 App：横屏全屏、存档用 localStorage、**完全离线可玩**，不请求网络。

- **直接下载安装**：[`IPO-PLEASE-1.0-debug.apk`](IPO-PLEASE-1.0-debug.apk)（577 KB，debug 签名）
- **包名** `com.ipoplease.game` · **版本** 1.0 (versionCode 1)
- **支持** Android 7.0+（minSdk 24），targetSdk 34

## 安装

1. 把 APK 下到手机（或 `adb install -r IPO-PLEASE-1.0-debug.apk`）
2. 首次安装需允许「安装未知来源应用」
3. debug 签名的包不能覆盖安装应用商店版本，两者包名相同记得先卸载

## 构建 APK（任选一种）
1. **Android Studio**：打开本文件夹 → 等 Gradle 同步 → Build > Build APK(s)。
   产物：`app/build/outputs/apk/debug/app-debug.apk`
2. **命令行**（装好 JDK 17 + Android SDK 34）：`gradle assembleDebug`
3. **GitHub Actions**：往仓库推一次代码，Actions 里 "Build APK" 跑完后下载产物 `IPO-PLEASE-apk`。

上架应用商店需要用自己的密钥签名 release 包，记得把 `.jks` / `local.properties` 排除在版本库外（`.gitignore` 已配置）。

## 实现说明

| 路径 | 内容 |
|---|---|
| `app/src/main/java/com/ipoplease/game/MainActivity.java` | 单 Activity + WebView：开 JS、开 DOM Storage（存档）、放开音效自动播放、沉浸式全屏、`onPause` 时暂停计时器 |
| `app/src/main/assets/` | 网页版游戏全部文件，`file:///android_asset/index.html` 加载 |
| `.github/workflows/` | GitHub Actions 自动打 debug 包 |

改了游戏逻辑或素材，直接替换 `app/src/main/assets/` 里的文件重新打包即可，Java 侧不用动。

## 致谢与许可

游戏原作 **《IPO, PLEASE · 请出示资金证明》** 作者 ctnyanya，仓库 <https://github.com/ipo-please/ipo-please.github.io>，在线版 <https://ipo-please.github.io>，MIT License（见 `app/src/main/assets/LICENSE`）。本仓库只是它的安卓 WebView 封装，游戏内容版权归原作者。
