# 糖葫芦浏览器 (Tanghulu Browser)

[![TestFlight 糖葫芦Browser](https://img.shields.io/badge/TestFlight-糖葫芦Browser_(自研内核)-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight 糖葫芦浏览器](https://img.shields.io/badge/TestFlight-糖葫芦浏览器_(系统内核)-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight 糖葫芦遥控器](https://img.shields.io/badge/TestFlight-糖葫芦遥控器_(iOS%2FWatch)-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store 糖葫芦投屏](https://img.shields.io/badge/App%20Store-糖葫芦投屏-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store 糖葫芦TV](https://img.shields.io/badge/App%20Store-糖葫芦TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/平台-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/协议-闭源-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-加入群组-blue?logo=telegram)](https://t.me/tanghulutvos)

**简体中文** | [English](README.md) | [Türkçe](README_TR.md) | [Français](README_FR.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md)

<p align="center">
  <img alt="糖葫芦" src="screenshot/Logo.png"/>
</p>

---

## 🌟 核心亮点与简介

**糖葫芦浏览器 (Tanghulu Browser)** 是一款**专为 Apple TV (tvOS) 深度定制的全能网页浏览器与视频播放神器**。我们重新定义了大屏电视上的网页浏览交互，针对 Apple TV 遥控器进行极致的操作与手势优化，让您在客厅大屏上以最爽的姿势自由冲浪！

* 📺 **电视大屏视听**：在 Apple TV 上畅快播放 **TikTok、抖音、腾讯视频、优酷、Bilibili** 等主流音视频平台。
* 🖱️ **极致遥控交互**：支持**点击模式/滚动模式/触摸模式/拖动模式**四种操作手势，完美解决电视浏览器操作不精准的痛点。
* ⚙️ **黑科技自定义**：内置强大的 **JavaScript 脚本管理器**，支持本地上传并执行自定义 JS，轻松实现自动登录、自定义全屏等高阶玩法。
* 🧭 **探索未来体验**：正在积极推进大模型智能语音控制、实时 AI 视频字幕翻译、WebKit 内核适配等多项前沿技术！

> 💡 **如果您觉得本项目对您有帮助，欢迎点亮右上角的 Star 🌟 关注我们，您的支持是我们持续优化的最大动力！**
> 
> 📌 因 Apple 政策限制，本项目目前保持闭源。欢迎加入我们的 [Telegram 交流群](https://t.me/tanghulutvos) 参与内测或获取最新消息。

---

## 🗺️ 项目开发路线图 (Roadmap)

我们正在全速探索项目的未来发展方向（包含大语言模型 LLM 深度集成、端侧 AI 交互等），欢迎查看我们最新的 [**Roadmap / 开发路线图**](roadmap.md) 获取详细的路线与规划！

---

## TestFlight 地址

目前提供两个 tvOS 浏览器测试版本以及配套的手机/手表遥控器，可根据需求选择安装：

| 应用名称 | TestFlight 地址 | 内核类型 | 主要区别与适用场景 |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser**（推荐） | https://testflight.apple.com/join/8Q5QZA5s | **自研浏览器内核** | 采用自研的浏览器内核，支持 MSE 媒体扩展与 WASM 等现代网页特性，可直接播放 **爱奇艺、CCTV 央视网直播、咪咕视频** 等 MSE 站点；功能更全面，但安装包与内存占用相对更高（**超过系统内存上限时会直接闪退**）。 |
| **糖葫芦浏览器** | https://testflight.apple.com/join/WpRhUUyp | **系统浏览器内核** | 使用 tvOS 系统内置内核，体积轻量、内存占用低、兼容 `tvOS 15.6+`；适合日常浏览 **抖音、腾讯视频、优酷、Bilibili、TikTok、YouTube** 等非 MSE 站点（**超过系统内存上限时通常表现为白屏或自动刷新**），受系统限制无法直接播放 MSE 视频。 |
| **糖葫芦遥控器**（配套） | https://testflight.apple.com/join/uZz9NZz4 | iOS / Watch 伴侣 | 扫码即可配对连接电视端（同时支持 tvOS 与 Android TV 浏览器），提供 MacBook 式多指触控板、播放进度同步与 AI 翻译协同（[开源仓库](https://github.com/never88gone/HSBRemoteBrowserTV)）。 |

> 💡 **如何选择**：如果需要看 **CCTV 央视网直播、爱奇艺、咪咕视频** 等网页视频，请优先安装 **糖葫芦Browser（自研内核版）**；如果设备较老或希望更省内存、更稳定轻量，可继续使用 **糖葫芦浏览器（系统内核版）**。两个版本可以同时安装在 Apple TV 上。

---

## 📱 App Store 正式版（免 TestFlight 90 天过期）

除了免费的 TestFlight 测试版本外，我们在 App Store 正式上架了同生态的 tvOS 大屏工具，**无需担心 90 天测试过期重装**，欢迎在 App Store 下载使用并支持本项目持续开发：

| 应用名称 | App Store 地址 | 授权方式 | 核心定位与适用场景 |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏** | <https://apps.apple.com/app/id6756602456> | 免费下载 / **$1.99/年** | 专为 Apple TV 打造的 **DLNA / HTTP 无线投屏接收端**：支持手机扫码推送视频链接、局域网投屏与大屏硬件加速播放（[详情仓库](https://github.com/never88gone/HSBTVGithubAppStore)）。 |
| **糖葫芦TV** | <https://apps.apple.com/app/id6757523851> | **$4.99 一次买断** | 专为 tvOS 打造的 **IPTV / M3U / EPG 电视播放器**：内置毫秒级死链智能检测与过滤引擎，秒开播放、支持远程/本地 EPG 节目指南与遥控器深度适配。 |

## 操作说明

1. 双击【播放/暂停】可显示包含更多选项的高级菜单
2. 长按【播放/暂停】可以直接打开播放器全屏播放视频
3. 点击【播放/暂停】可以控制视频的播放暂停
4. 点击【菜单】按钮可返回，或在根页面上退出
5. 点击【左/右】按钮可以控制视频的快进，向左向右滑动触控区域可以控制视频的快进（需要到设置中打开）
6. 点击【上/下】按钮可以控制页面往下滚动，部分网页可以控制视频的上翻/下翻操作
7. 双击触摸区域，可以实现光标模式/滚动模式/触摸模式/拖动模式的切换：
   - **点击模式**：光标显示在页面上，点击触摸区域后实现页面的点击事件，部分页面采用的是 iframe 内嵌页面，可以长按 iframe 区域，新开窗口打开 iframe
   - **滚动模式**：通过触摸区域的上下滑动，点击上下按钮，实现页面的滚动
   - **触摸模式**：触摸区域点击使用 mousedown、mouseend 实现点击，页面上的按钮需要使用点击模式点不中，有些验证码页面可以尝试使用，滚动实现 mousemove，有些需要滑动鼠标才能显示的页面可以尝试使用
   - **拖动模式**：长按触摸区域选择需要拖动的元素，实现元素的拖动
8. 注意：如果当前网页正在播放视频，【播放/暂停】会被系统拦截，点击第一下会暂停视频，长按、双击操作都需要再次操作

## 首页

这里需要注意，首页有可能是个时钟，是为了避免 Apple 审核。当首页显示时钟的时候需要双击播放按钮，就会出现当前首页。

目前只有一个工具，输入 URL，会跳转到对应的网页上。

<p align="center">
  <img alt="糖葫芦首页" src="screenshot/home.png" />
</p>

## 收藏

收藏的页面会显示到这里。

## 历史

浏览历史记录会显示到这里。

## 设置

App 的相关设置会显示在这里。

<p align="center">
  <img alt="糖葫芦设置" src="screenshot/setting.png" />
</p>

## 浏览器

以抖音为例子，首页进入抖音，可以通过触摸板控制鼠标位置，双击播放按钮，可以弹出高级选项，上下按钮可以上一个、下一个视频。

<p align="center">
  <img alt="糖葫芦浏览器" src="screenshot/browser.png" />
</p>

如果当前页面正在播放视频，可以通过左右按键显示播放进度，并且可以调整进度，进度栏显示在页面的顶部。

<p align="center">
  <img alt="视频播放进度" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="验证码拖动效果" src="screenshot/验证码拖动效果.gif" />
</p>

## 自定义玩法

可以将本地上传的 JavaScript 文件上传到 App 中，实现高级自定义功能。

### 脚本管理器

通过脚本管理器，可以上传和管理自定义 JS 脚本文件。

<p align="center">
  <img alt="脚本管理器" src="screenshot/scriptmanager.png" />
</p>

### 网站设置

在网站设置中，可以为特定网站设置自定义脚本，设置在以下时机执行：

- **自定义全屏**：进入全屏时执行
- **退出全屏**：退出全屏时执行
- **加载完成后**：页面加载完成后执行

<p align="center">
  <img alt="网站设置" src="screenshot/douyinsetting.png" />
</p>

### 自定义按钮

在高级菜单中，可以添加自定义按钮，点击按钮即可执行对应的 JS 脚本。

<p align="center">
  <img alt="自定义按钮" src="screenshot/custombtn.gif" />
</p>

### 脚本自动执行

可以编写脚本实现自动登录、自动点击等操作。例如，通过编写脚本实现抖音的自动登录。

<p align="center">
  <img alt="脚本自动执行" src="screenshot/自动脚本_final.gif" />
</p>

## 已知问题

目前已知短期无法解决的 Bug：

1. **播放控制冲突**：当页面正在播放视频时，Play/Pause 按键会被系统拦截，需要先暂停视频才能使用其他功能（也可配合手机端【糖葫芦遥控器】辅助操作）

> 💡 **小提示**：原系统内核版的 MSE 视频播放限制已在自研内核版【糖葫芦Browser】（<https://testflight.apple.com/join/8Q5QZA5s>）中解决；常规内嵌 `iframe` 也已支持**强力点击 / 原生点击模式**穿透（或在点击模式下长按在新窗口打开）。如遇到个别严格沙箱隔离的 `iframe` 仍无法操作，请优先尝试切换点击模式或长按新窗口打开。

## 注意事项

### 内存不足问题

不同内核在超过系统内存上限时的表现不同：

- **糖葫芦Browser（自研内核版）**：由于自研内核在 App 主进程内运行，内存占用一旦超过系统上限，**会直接闪退**。
- **糖葫芦浏览器（系统内核版）**：由于系统内核的网页渲染运行在独立进程中，内存超出上限时一般只回收渲染进程，**表现为网页白屏或频繁自动刷新**。

**原因：**

1. 最新款的 Apple TV 只有 4GB 内存，旧款的内存更少
2. Apple 的内存是内存与显存共用的，现在电视都是 4K 分辨率，显存占用了大量内存
3. tvOS 26 的液态玻璃效果非常占用内存
4. 实际 App 能用的内存很有限，浏览器又是个吃内存的大户，特别是模拟成电脑时，网页端识别为电脑端后，内存使用更激进。所以这个问题目前暂时无法完全解决
5. 无论系统内核版【糖葫芦浏览器】还是自研内核版【糖葫芦Browser】，浏览器占用内存时都不会强制关闭其他应用；如果后台其他应用占用内存过多，会影响页面加载或导致闪退/白屏，需要用户手动关闭。其中自研内核版因支持更多现代网页特性，内存占用相对系统内核版更高

**解决办法：**

1. 关闭后台其他应用
2. 重启设备
3. 在 tvOS 26 的设置中关闭 Apple TV 的动态玻璃效果
4. 浏览非 MSE 站点若频繁闪退，可切换使用系统内核（在【糖葫芦Browser】设置中切换为 WebKit，或改用【糖葫芦浏览器】）
5. 升级到新款 Apple TV

## 常见问题 (FAQ)

### Q1：如何在 Apple TV 上看网页视频（Bilibili、抖音、YouTube、爱奇艺、CCTV 直播等）？
1. 在 Apple TV 上通过上方的 **TestFlight** 链接安装 **糖葫芦Browser（自研内核）** 或 **糖葫芦浏览器（系统内核）**。
2. 遇到 **爱奇艺、CCTV 央视网直播、咪咕视频** 等依赖 MSE 的网站时，请使用 **糖葫芦Browser（自研内核）**；日常看抖音、Bilibili、YouTube、TikTok 等站点，系统内核版更轻量省内存。
3. 配合手机端或 Apple Watch 端的 **糖葫芦遥控器**（[开源地址](https://github.com/never88gone/HSBRemoteBrowserTV)），可以实现 MacBook 触控板级操作与快速输入网址。

### Q2：TestFlight 版本和 App Store 正式版（糖葫芦投屏 / 糖葫芦TV）有什么区别？
* **TestFlight 版** 提供完整的实验性浏览器功能，每 90 天需更新一次测试版。
* **App Store 正式版**（[糖葫芦投屏](https://apps.apple.com/app/id6756602456) / [糖葫芦TV](https://apps.apple.com/app/id6757523851)）永久稳定上架、支持后台自动更新，分别专注于大屏无线投屏接收与 IPTV/M3U 高性能直播播放；购买正式版也能直接支持开发者持续维护整个开源及 tvOS 生态。

### Q3：为什么有时打开 App 首页显示的是一个时钟？
这是针对 tvOS 商店环境的兼容交互设计。当首页显示全屏时钟时，只需**双击遥控器上的【播放/暂停】按钮**即可进入操作首页。

## 更新日志

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Telegram 群组

- [https://t.me/tanghulutvos](https://t.me/tanghulutvos)

<p align="center">
  <img alt="Telegram 群组" src="screenshot/telegram_icon.png" />
</p>

## 致谢

- [debugly/fsplayer](https://github.com/debugly/fsplayer)
- [ikishorek/TVVLCKit](https://github.com/ikishorek/TVVLCKit)
- [SnapKit/Masonry](https://github.com/SnapKit/Masonry)
- [jsonmodel/jsonmodel](https://github.com/jsonmodel/jsonmodel)
- [CocoaLumberjack/CocoaLumberjack](https://github.com/CocoaLumberjack/CocoaLumberjack)
- [SDWebImage/SDWebImage](https://github.com/SDWebImage/SDWebImage)
- [zattoo/TvOSSlider](https://github.com/zattoo/TvOSSlider)
- [lechium/KBBulletinView](https://github.com/lechium/KBBulletinView)
- [vtourraine/VTAcknowledgementsViewController](https://github.com/vtourraine/VTAcknowledgementsViewController)
- [AliSoftware/Reusable](https://github.com/AliSoftware/Reusable)
- [nicklockwood/GZIP](https://github.com/nicklockwood/GZIP)
- [robbiehanson/CocoaAsyncSocket](https://github.com/robbiehanson/CocoaAsyncSocket)
- [SwiftyJSON/SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON)
- [yichengchen/swifter](https://github.com/yichengchen/swifter)
- [mattt/Ono](https://github.com/mattt/Ono)
- [yichengchen/ATV-Bilibili-demo](https://github.com/yichengchen/ATV-Bilibili-demo)
- [steventroughtonsmith/tvOSBrowser](https://github.com/steventroughtonsmith/tvOSBrowser)
