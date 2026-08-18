# 安卓 APK

仅当 intake 的 `APK=是`。默认不要打包装。公开发布包**不带任何站点地址**，第一次打开由用户自己填 `/dsh`。

## 公开下载（优先）

| 项 | 地址 |
|---|---|
| 直接下载 | https://github.com/MrLukezy/dsh-cloud-gateway/releases/download/v1.1.0/dsh.apk |
| 发布页 | https://github.com/MrLukezy/dsh-cloud-gateway/releases/tag/v1.1.0 |
| 历史/新版本 | https://github.com/MrLukezy/dsh-cloud-gateway/releases |

`v1.0.0` 曾写死现网站点，**不要再发这个链接**。只要 `v1.1.0` 或更新。

发给用户时同时写清：

1. 点直接下载，拿到 `dsh.apk`
2. 安装时允许未知来源
3. 桌面图标名称是 **DeepSeek**，包名 `cn.lukezystudio.dsh`
4. 打开后填**用户自己的**工作台地址，例如 `http://用户的域名或公网IP/dsh`
5. 不要替用户填任何现成站点；AI 也不要默认报出作者自己的域名
6. 以后要换地址：在工作台根页按返回，选「更换地址」

`APK=否` 或没提：只给浏览器地址，不要提安装包。

新服务器和现网用**同一个** APK，不再按域名分流、不再改 `HOME` 重打。

## 验收

安装后应先看到「工作台地址」输入页，输入框是空的或只有通用占位 `http://192.168.0.10:8080/dsh`，**不能**预填任何真实站点。填用户自己的 `/dsh` 后能进登录页。

## 只有要改壳本身时才动源码

作者本机工程（部署小白机不需要）：

| 项 | 位置 |
|---|---|
| 工程 | `C:\Users\elex\Projects\dsh-android` |
| 本机副本 | `C:\Users\elex\Projects\dsh-android\dsh.apk` |
| 构建产物 | `app/build/outputs/apk/debug/app-debug.apk` |

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-17.0.20.8-hotspot"
$env:ANDROID_HOME = "C:\Users\elex\Android\Sdk"
$env:Path = "$env:JAVA_HOME\bin;C:\Users\elex\Android\gradle-7.6.3\bin;" + $env:Path
Set-Location C:\Users\elex\Projects\dsh-android
gradle.bat assembleDebug --no-daemon
Copy-Item -Force app\build\outputs\apk\debug\app-debug.apk dsh.apk
gh release create v1.x.0 dsh.apk --repo MrLukezy/dsh-cloud-gateway --title "DeepSeek 安卓壳 vx.x.0" --notes "首次打开自填工作台地址，包内不带站点。"
```

站点是 HTTP 时保持 `android:usesCleartextTraffic="true"`；用户自己上了 HTTPS，填 `https://...` 即可。

本机原先没有 Android SDK。命令行工具和 platform 34 在 `C:\Users\elex\Android\Sdk`，Gradle 7.6.3 在 `C:\Users\elex\Android\gradle-7.6.3`。JDK 11 打不动新 sdkmanager，用过 Temurin 17。

WebView 已开 JS、DOM Storage，并实现 `onShowFileChooser`，否则回形针选不了文件。同主机名留在应用内，外链走系统浏览器。
