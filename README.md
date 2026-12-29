# Tanghulu Browser

[![TestFlight Tanghulu Browser](https://img.shields.io/badge/TestFlight-Tanghulu%20Browser%20(Custom%20Engine)-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight System Engine](https://img.shields.io/badge/TestFlight-System%20Engine%20Edition-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight Remote](https://img.shields.io/badge/TestFlight-Remote%20(iOS%2FWatch)-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store Tanghulu Cast](https://img.shields.io/badge/App%20Store-Tanghulu%20Cast-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store Tanghulu TV](https://img.shields.io/badge/App%20Store-Tanghulu%20TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/Platform-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/License-Closed%20Source-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-Join%20Chat-blue?logo=telegram)](https://t.me/tanghulutvos)

[简体中文](README_ZH.md) | **English** | [Türkçe](README_TR.md) | [Français](README_FR.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md)

<p align="center">
  <img alt="Tanghulu" src="screenshot/Logo.png"/>
</p>

---

## 🌟 Introduction & Core Highlights

**Tanghulu Browser** is a **fully featured web browser and video playback tool deeply tailored for Apple TV (tvOS)**. We have re-engineered large-screen interaction to deliver an incredibly smooth, intuitive browsing experience customized for the Apple TV remote.

* 📺 **Uncompressed Big-Screen Streaming**: Effortlessly stream videos on **TikTok, Douyin, YouTube, Tencent Video, Bilibili**, and more directly on Apple TV.
* 🖱️ **Optimized Remote Gestures**: Supports four specialized control modes—**Click, Scroll, Touch, and Drag**—to resolve any precision and input challenges on TV browsers.
* ⚙️ **Powerful Custom Scripting**: Built-in **JavaScript Script Manager** allows uploading local JS files to auto-execute tasks like automated logins, customized full-screen adjustments, and much more.
* 🧭 **AI & Future-Proof Technologies**: Actively developing next-generation features, including LLM-driven voice navigation, real-time AI subtitle translations, and custom WebKit runtime optimizations.

> 💡 **If you find this project helpful, please give us a Star 🌟 at the top-right corner to show your support!**
> 
> 📌 Due to Apple ecosystem policy constraints, this repository will likely remain closed-source. Join our [Telegram Group](https://t.me/tanghulutvos) to get beta updates!

---

## 🗺️ Project Roadmap

We are moving fast to expand Tanghulu Browser's boundaries, including deep LLM integrations, on-device AI remote synergy, and next-gen TV experiences. Please read our [**Roadmap / Future Plans**](roadmap.md) to explore what's coming next!

---

## TestFlight URLs

Two tvOS browser TestFlight editions and the companion remote app are currently available:

| App | TestFlight URL | Engine | Differences & Best For |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser** (Recommended) | <https://testflight.apple.com/join/8Q5QZA5s> | **In-house Custom Engine** | Powered by our in-house custom browser engine with MSE & WASM support. Capable of playing **iQIYI, CCTV Live, Migu Video**, and other MSE-based streaming sites on Apple TV. More capable, with a larger app size and higher memory usage (**crashes directly if memory exceeds the system limit**). |
| **糖葫芦浏览器** | <https://testflight.apple.com/join/WpRhUUyp> | **System Web Engine** | Uses the built-in tvOS system web engine. Lightweight with lower memory footprint and broad `tvOS 15.6+` compatibility. Great for **Douyin, Tencent Video, Youku, Bilibili, TikTok, YouTube**, etc. (**shows a white screen or reloads automatically if memory exceeds the limit**), but cannot play MSE streams due to tvOS system limitations. |
| **Tanghulu Remote** (Companion) | <https://testflight.apple.com/join/uZz9NZz4> | iOS / Watch Companion | Scan the TV QR code to pair (works with both tvOS and Android TV browsers). Features a MacBook-style multi-touch trackpad, playback progress sync, and AI translation synergy ([Open Source Repo](https://github.com/never88gone/HSBRemoteBrowserTV)). |

> 💡 **Which one should I choose?** Install **糖葫芦Browser (Custom Engine)** if you need **CCTV Live, iQIYI, Migu Video**, or other MSE video sites; keep **糖葫芦浏览器 (System Engine)** if you prefer lower memory usage on older devices. Both apps can be installed side by side on Apple TV.

---

## 📱 App Store Releases (No 90-Day TestFlight Expiry)

In addition to the free TestFlight builds, we also publish official tvOS companion apps on the App Store—no 90-day beta expiration, automatic updates, and a direct way to support ongoing development:

| App | App Store Link | Pricing | Positioning & Best For |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏 (Tanghulu Cast)** | <https://apps.apple.com/app/id6756602456> | Free / **$1.99/yr** | Universal **DLNA & HTTP wireless casting receiver** for Apple TV: scan a QR code on your phone to push web or local media streams to the big screen ([Repo](https://github.com/never88gone/HSBTVGithubAppStore)). |
| **糖葫芦TV (Tanghulu TV)** | <https://apps.apple.com/app/id6757523851> | **$4.99 One-time** | High-performance **IPTV / M3U / EPG player** for tvOS: scans M3U/M3U8 playlists in milliseconds to filter out dead links, supports remote/local EPG guides, and pairs seamlessly with the Apple TV Remote. |

## Operation Instructions

1. Double-click **[Play/Pause]** to display an advanced menu with more options
2. Long press **[Play/Pause]** to directly open the player in fullscreen mode
3. Click **[Play/Pause]** to control video playback/pause
4. Click **[Menu]** button to go back, or exit when on the root page
5. Click **[Left/Right]** buttons to control video fast-forward/rewind, or swipe left/right on the touch area (needs to be enabled in settings)
6. Click **[Up/Down]** buttons to scroll the page, or on some websites to navigate to previous/next video
7. Double-click the touch area to switch between cursor mode/scroll mode/touch mode/drag mode:
   - **Click Mode**: Cursor is displayed on the page, clicking the touch area triggers page click events. For pages using iframes, you can long press the iframe area to open it in a new window
   - **Scroll Mode**: Scroll the page by swiping up/down on the touch area or clicking up/down buttons
   - **Touch Mode**: Touch area clicks use mousedown/mouseup to implement clicks. Use this mode for buttons that can't be clicked in click mode, or for CAPTCHA pages. Scrolling implements mousemove, useful for pages that require mouse movement to display certain elements
   - **Drag Mode**: Long press the touch area to select an element to drag, then drag it
8. **Note**: If the current webpage is playing a video, **[Play/Pause]** will be intercepted by the system. The first click will pause the video, and long press/double-click operations will require another action

## Home

Note: The home page might display a clock to avoid Apple's review. When the clock is displayed, double-click the play button to access the actual home page.

Currently, there's only one tool: enter a URL to navigate to the corresponding webpage.

<p align="center">
  <img alt="Tanghulu Home" src="screenshot/home.png" />
</p>

## Favorites

Bookmarked pages will be displayed here.

## History

Browsing history will be displayed here.

## Settings

App-related settings are displayed here.

<p align="center">
  <img alt="Tanghulu Settings" src="screenshot/setting.png" />
</p>

## Browser

Using Douyin as an example, you can access Douyin from the home page and control the mouse position using the trackpad. Double-click the play button to bring up advanced options. Use up/down buttons to navigate to previous/next video.

<p align="center">
  <img alt="Tanghulu Browser" src="screenshot/browser.png" />
</p>

If the current page is playing a video, you can use left/right buttons to display the playback progress and adjust it. The progress bar is displayed at the top of the page.

<p align="center">
  <img alt="Video Playback Progress" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="CAPTCHA Drag Effect" src="screenshot/验证码拖动效果.gif" />
</p>

## Custom Features

You can upload local JavaScript files to the app to implement advanced custom features.

### Script Manager

Through the script manager, you can upload and manage custom JS script files.

<p align="center">
  <img alt="Script Manager" src="screenshot/scriptmanager.png" />
</p>

### Website Settings

In website settings, you can set custom scripts for specific websites to execute at the following times:

- **Custom Fullscreen**: Execute when entering fullscreen
- **Exit Fullscreen**: Execute when exiting fullscreen
- **After Loading**: Execute after page loading is complete

<p align="center">
  <img alt="Website Settings" src="screenshot/douyinsetting.png" />
</p>

### Custom Buttons

In the advanced menu, you can add custom buttons that execute corresponding JS scripts when clicked.

<p align="center">
  <img alt="Custom Buttons" src="screenshot/custombtn.gif" />
</p>

### Script Auto-Execution

You can write scripts to implement automatic login, automatic clicking, and other operations. For example, writing a script to automatically log in to Douyin.

<p align="center">
  <img alt="Script Auto-Execution" src="screenshot/自动脚本_final.gif" />
</p>

## Known Issues

Currently known bugs that cannot be resolved in the short term:

1. **Playback Control Conflict**: When a video is playing on the page, the Play/Pause button is intercepted by the system and requires pausing the video first before using other functions (you can also use the companion **Tanghulu Remote** app for easier control)

> 💡 **Tip**: The MSE video playback limitation of the system-engine edition has been resolved in the custom-engine **糖葫芦Browser** (<https://testflight.apple.com/join/8Q5QZA5s>). Common embedded `iframe` interactions are also supported via **Force Click / Native Click** modes (or long-press in Click Mode to open in a new window). If a strictly sandboxed `iframe` still does not respond, try switching click modes or opening it in a new window.

## Important Notes

### Memory Shortage Issues

Behavior when memory exceeds the tvOS limit differs by engine:

- **糖葫芦Browser (Custom Engine)**: Because the custom engine runs inside the app's main process, exceeding the system memory limit **causes the app to crash directly**.
- **糖葫芦浏览器 (System Engine)**: Because the system web engine renders in a separate process, exceeding the limit only terminates the renderer, which **usually appears as a white screen or frequent page reloads**.

**Reasons:**

1. The latest Apple TV only has 4GB of memory, and older models have even less
2. Apple's memory is shared between RAM and VRAM. With modern TVs being 4K, VRAM consumes a significant amount of memory
3. tvOS 26's fluid glass effect consumes a lot of memory
4. The actual memory available to apps is very limited. Browsers are memory-intensive, especially when simulating a desktop environment. When webpages recognize the device as a desktop, memory usage becomes even more aggressive. This issue cannot be fully resolved in the short term
5. Neither the system-engine **糖葫芦浏览器** nor the custom-engine **糖葫芦Browser** forcefully closes other background apps when consuming memory; if other apps take up too much memory, pages may crash or turn white, and users need to close them manually. The custom-engine edition supports more modern web features and therefore uses more memory than the system-engine edition

**Solutions:**

1. Close other background applications
2. Restart the device
3. Disable the dynamic glass effect in tvOS 26 settings for Apple TV
4. If non-MSE sites crash frequently, switch to the system engine (select WebKit in **糖葫芦Browser** settings, or use **糖葫芦浏览器**)
5. Upgrade to a newer Apple TV model

## FAQ

### Q1: How can I watch web videos (YouTube, TikTok, Bilibili, Douyin, CCTV Live) on Apple TV?
1. Install **糖葫芦Browser (Custom Engine)** or **糖葫芦浏览器 (System Engine)** from the TestFlight links above.
2. Use **糖葫芦Browser (Custom Engine)** for MSE-heavy streaming sites (such as iQIYI, CCTV Live, or Migu Video), or **System Engine** for lighter memory usage on YouTube, TikTok, Douyin, and Bilibili.
3. Pair with **Tanghulu Remote** on iPhone or Apple Watch ([Open Source Repo](https://github.com/never88gone/HSBRemoteBrowserTV)) for trackpad gestures and fast URL entry.

### Q2: What is the difference between the TestFlight editions and the App Store editions?
* **TestFlight editions** provide full experimental browser capabilities for beta testers and expire every 90 days per Apple TestFlight rules.
* **App Store editions** ([Tanghulu Cast](https://apps.apple.com/app/id6756602456) and [Tanghulu TV](https://apps.apple.com/app/id6757523851)) never expire, receive automatic App Store updates, focus on wireless DLNA/HTTP casting and high-speed M3U/EPG IPTV playback respectively, and directly fund continued development of this ecosystem.

### Q3: Why does the home screen sometimes display a clock?
For compatibility with tvOS storefront guidelines, the app may display a clock screen on launch. Simply **double-click the [Play/Pause] button** on your Apple TV remote to enter the main workspace.

## Release Notes

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Telegram Group

- <https://t.me/tanghulutvos>

<p align="center">
  <img alt="Telegram Group" src="screenshot/telegram_icon.png" />
</p>

## Acknowledgments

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
