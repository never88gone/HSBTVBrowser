# 탕후루 브라우저 (Tanghulu Browser)

[![TestFlight 糖葫芦Browser](https://img.shields.io/badge/TestFlight-糖葫芦Browser_%28자체%20엔진%29-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight 糖葫芦浏览器](https://img.shields.io/badge/TestFlight-糖葫芦浏览器_%28시스템%20엔진%29-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight 탕후루 리모컨](https://img.shields.io/badge/TestFlight-리모컨_%28iOS%2FWatch%29-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store 糖葫芦投屏](https://img.shields.io/badge/App%20Store-糖葫芦投屏-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store 糖葫芦TV](https://img.shields.io/badge/App%20Store-糖葫芦TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/플랫폼-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/라이선스-클로즈드%20소스-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-그룹%20참여-blue?logo=telegram)](https://t.me/tanghulutvos)

[简体中文](README_ZH.md) | [English](README.md) | [Türkçe](README_TR.md) | [Français](README_FR.md) | [日本語](README_JA.md) | **한국어** | [Español](README_ES.md)

<p align="center">
  <img alt="Tanghulu" src="screenshot/Logo.png"/>
</p>

---

## 🌟 주요 특징 및 소개

**탕후루 브라우저 (Tanghulu Browser)**는 **Apple TV (tvOS)에 깊게 커스터마이징된 다기능 웹 브라우저 및 비디오 재생 도구**입니다. 대화면 TV에서의 브라우징 경험을 재정의하고, Apple TV 리모컨에 최적화된 직관적이고 부드러운 조작 방식을 제공합니다.

* 📺 **대화면 비디오 스트리밍**: Apple TV에서 **TikTok, Douyin(抖音), Tencent Video, Youku, Bilibili** 등의 주요 비디오 플랫폼을 편리하게 감상할 수 있습니다.
* 🖱️ **리모컨 최적화 제스처 조작**: **클릭, 스크롤, 터치, 드래그**의 4가지 전용 제어 모드를 지원하여 TV용 브라우저의 마우스 제어 조작 문제를 완벽하게 해결합니다.
* ⚙️ **강력한 스크립트 사용자 지정**: 강력한 **JavaScript 스크립트 관리자**가 내장되어 있어, 로컬에서 JS 파일을 업로드 및 실행하여 자동 로그인 및 사용자 지정 전체 화면을 쉽게 구현할 수 있습니다.
* 🧭 **미래를 선도하는 기능 탐색**: 대화면을 위한 스마트 음성 제어, 실시간 AI 비디오 자막 번역, 독자적인 WebKit 엔진 빌드 등 최첨단 연구 및 기술 개발을 진행 중입니다!

> 💡 **이 프로젝트가 도움이 되셨다면, 오른쪽 상단의 Star 🌟 버튼을 클릭하여 많은 지원과 응원 부탁드립니다! 여러분의 관심은 저희가 지속적으로 최적화할 수 있는 가장 큰 원동력입니다!**
> 
> 📌 Apple의 정책 제한으로 인해 이 프로젝트는 현재 클로즈드 소스로 유지될 가능성이 높습니다. 베타 테스트 참여 및 최신 소식은 [Telegram 그룹](https://t.me/tanghulutvos)에 참여해 주세요!


---

## 🗺️ 프로젝트 개발 로드맵 (Roadmap)

저희는 현재 대형 언어 모델 (LLM)의 긴밀한 통합과 온디바이스 로컬 AI 리모컨 협업 등 본 프로젝트의 차세대 기능들을 빠른 속도로 확장하고 있습니다. 앞으로의 자세한 개발 계획은 [**Roadmap / 개발 로드맵**](roadmap.md)을 통해 확인해 보세요!

---

## TestFlight URL

현재 두 가지 tvOS 브라우저 TestFlight 버전과 연동 리모컨 앱을 제공하고 있습니다:

| 앱 이름 | TestFlight URL | 엔진 유형 | 주요 차이점 및 추천 용도 |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser** (추천) | <https://testflight.apple.com/join/8Q5QZA5s> | **자체 개발 브라우저 엔진** | 자체 개발한 브라우저 엔진을 탑재하여 MSE 및 WASM을 지원합니다. Apple TV에서 **iQIYI, CCTV 라이브, Migu Video** 등 MSE 기반 스트리밍 사이트를 직접 재생할 수 있습니다. 기능이 풍부하지만 앱 용량과 메모리 사용량이 상대적으로 높습니다(**메모리 한도 초과 시 앱이 즉시 강제 종료됩니다**). |
| **糖葫芦浏览器** | <https://testflight.apple.com/join/WpRhUUyp> | **시스템 웹 엔진** | tvOS 기본 내장 웹 엔진을 사용합니다. 가볍고 메모리 사용량이 적으며 `tvOS 15.6+`를 폭넓게 지원합니다. **Douyin, Tencent Video, Youku, Bilibili, TikTok, YouTube** 등 비 MSE 사이트에 적합하지만(**메모리 한도 초과 시 보통 흰 화면이나 자동 새로 고침으로 나타납니다**), 시스템 제한으로 MSE 영상은 재생할 수 없습니다. |
| **탕후루 리모컨** (연동 앱) | <https://testflight.apple.com/join/uZz9NZz4> | iOS / Watch 컴패니언 | TV의 QR 코드를 스캔하여 페어링합니다(tvOS 및 Android TV 브라우저 동시 지원). MacBook 스타일 멀티터치 트랙패드, 재생 진행률 동기화 및 AI 번역 연동을 제공합니다([오픈소스 저장소](https://github.com/never88gone/HSBRemoteBrowserTV)). |

> 💡 **선택 가이드**: **CCTV 라이브, iQIYI, Migu Video** 등 MSE 기반 영상을 시청하려면 **糖葫芦Browser(자체 엔진 버전)**를 설치하세요. 구형 기기나 더 가볍고 낮은 메모리 사용량을 원하시면 **糖葫芦浏览器(시스템 엔진 버전)**를 계속 사용하실 수 있습니다. 두 앱은 Apple TV에 동시에 설치할 수 있습니다.

---

## 📱 App Store 정식 버전 (TestFlight 90일 만료 없음)

무료 TestFlight 베타 버전 외에도 App Store에 공식 tvOS 앱을 출시했습니다. **90일 만료 없이 자동 업데이트를 지원**하며 프로젝트의 지속적인 개발을 후원하실 수 있습니다:

| 앱 이름 | App Store URL | 가격 | 주요 특징 및 추천 용도 |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏 (Tanghulu Cast)** | <https://apps.apple.com/app/id6756602456> | 무료 / **$1.99/년** | Apple TV용 **DLNA / HTTP 무선 캐스팅 수신기**: 휴대폰으로 QR 코드를 스캔해 웹 영상 및 로컬 미디어를 대화면으로 전송합니다([저장소](https://github.com/never88gone/HSBTVGithubAppStore)). |
| **糖葫芦TV (Tanghulu TV)** | <https://apps.apple.com/app/id6757523851> | **$4.99 평생 소장** | tvOS용 고성능 **IPTV / M3U / EPG 플레이어**: 밀리초 단위로 죽은 링크를 자동 필터링하여 즉시 재생하며, EPG 편성표와 리모컨 조작을 완벽 지원합니다. |

## 조작 방법

1. **[재생/일시정지]** 버튼을 더블 클릭하면 더 많은 옵션이 포함된 고급 메뉴가 표시됩니다
2. **[재생/일시정지]**를 길게 누르면 플레이어를 전체 화면 모드로 직접 엽니다
3. **[재생/일시정지]**를 클릭하여 비디오 재생/일시정지를 제어합니다
4. **[메뉴]** 버튼을 클릭하여 뒤로 가거나, 루트 페이지에 있을 때 종료합니다
5. **[좌/우]** 버튼을 클릭하여 비디오를 빨리 감거나 되감습니다. 또는 터치 영역에서 좌/우로 전환힙니다(설정에서 활성화 필요)
6. **[상/하]** 버튼을 클릭하여 페이지를 스크롤하거나, 일부 웹사이트에서는 이전/다음 비디오로 이동합니다
7. 터치 영역을 더블 클릭하여 커서 모드 / 스크롤 모드 / 터치 모드 / 드래그 모드 간에 전환합니다:
   - **클릭 모드**: 커서가 페이지에 표시되며 터치 영역을 클릭하면 페이지 클릭이 발생합니다. iframe이 있는 페이지에서는 iframe 영역을 길게 눌러 새 창에서 엽니다
   - **스크롤 모드**: 터치 영역에서 위/아래로 스크롤하거나 상/하 버튼을 사용하여 페이지를 스크롤합니다
   - **터치 모드**: 버튼 등 클릭 모드로 누르기 어려운 요소에 사용됩니다 (mousedown / mouseup 지원)
   - **드래그 모드**: 드래그할 요소를 선택하기 위해 터치 공간을 길게 누른 다음 이동시킵니다
8. **참고**: 현재 웹페이지에서 비디오가 재생되고 있다면, 시스템이 **[재생/일시정지]** 버튼을 가로챕니다. 첫 번째 클릭은 비디오를 일시 중지하기만 합니다

## 홈

참고: Apple의 검토를 피하기 위해 홈 페이지 에는 시계가 표시될 수 있습니다. 시계가 표시된 경우 재생 버튼을 더블 클릭해야 실제 홈 페이지에 접근할 수 있습니다.

현재 홈 화면에서는 URL을 입력하여 해당 웹페이지로 이동할 수 있습니다.

<p align="center">
  <img alt="Tanghulu 홈" src="screenshot/home.png" />
</p>

## 즐겨찾기

즐겨찾기에 등록된 페이지가 여기에 표시됩니다.

## 시청기록

인터넷 사용 기록이 여기에 표시됩니다.

## 설정

앱 관련 설정이 여기에 표시됩니다.

<p align="center">
  <img alt="Tanghulu 설정" src="screenshot/setting.png" />
</p>

## 브라우저 기능

Douyin을 예로 들면 홈 페이지를 통해 Douyin에 접속 할 수 있으며 터치 패드를 사용하여 마우스 위치를 제어할 수 있습니다. 재생 버튼을 더블 클릭하여 고급 옵션을 표시합니다.

<p align="center">
  <img alt="Tanghulu 브라우저" src="screenshot/browser.png" />
</p>

비디오 재생 중인 경우 좌우 버튼을 사용해 진행률 막대를 조절 할 수 있습니다.

<p align="center">
  <img alt="Video Playback Progress" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="CAPTCHA 드래그 효과" src="screenshot/验证码拖动效果.gif" />
</p>

## 사용자 지정 기능

로컬 JavaScript 파일을 앱에 업로드하여, 고급 사용자 지정 기능을 구현할 수 있습니다.

### 스크립트 관리자

스크립트 관리자를 통해, 사용자 지정 JS 스크립트를 관리할 수 있습니다.

<p align="center">
  <img alt="Script Manager" src="screenshot/scriptmanager.png" />
</p>

### 웹사이트 설정

다음 이벤트 실행 타이밍에 사용자 지정 스크립트를 추가 할 수 있습니다:

- **Full Screen 진입 시**: 전체 화면 진입 시
- **Full Screen 종료 시**: 전체 화면 종료 시
- **로딩 완료 후**: 페이지 로딩 완료 후

<p align="center">
  <img alt="Website Settings" src="screenshot/douyinsetting.png" />
</p>

### 사용자 지정 버튼

고급 메뉴에 버튼 클릭 이벤트시 작동하는 JS 스크립트 버튼을 추가 할 수 있습니다.

<p align="center">
  <img alt="Custom Buttons" src="screenshot/custombtn.gif" />
</p>

### 스크립트 자동 실행

자동 로그인 등의 조작을 위한 스크립트를 작성하여 자동화 할 수 있습니다.

<p align="center">
  <img alt="Script Auto-Execution" src="screenshot/自动脚本_final.gif" />
</p>

## 알려진 문제

단기간에 해결할 수 없는 일부 버그가 존재합니다:

1. **재생 충돌 버그**: 영상이 재생중일때 재생/일시정지 버튼은 시스템 인터셉트가 발생합니다(연동 앱인 **탕후루 리모컨**을 함께 사용하면 편리합니다).

> 💡 **팁**: 시스템 엔진 버전의 MSE 재생 제한은 자체 개발 엔진 버전인 **糖葫芦Browser**(<https://testflight.apple.com/join/8Q5QZA5s>)에서 해결되었습니다. 일반적인 `iframe` 상호작용도 **강력 클릭 / 네이티브 클릭 모드**를 통해 지원됩니다(클릭 모드에서 길게 눌러 새 창으로 열 수도 있습니다). 엄격히 격리된 일부 `iframe`이 응답하지 않을 경우 클릭 모드를 전환하거나 새 창에서 열어 보세요.

## 중요 공지사항

### 메모리 부족 현상

tvOS 메모리 한도를 초과할 때의 동작은 엔진에 따라 다릅니다:

- **糖葫芦Browser (자체 개발 엔진 버전)**: 앱의 메인 프로세스에서 실행되므로 메모리 한도를 초과하면 **앱이 즉시 강제 종료(크래시)**됩니다.
- **糖葫芦浏览器 (시스템 엔진 버전)**: 렌더링이 별도 프로세스에서 실행되므로 메모리 부족 시 보통 **흰 화면이나 잦은 새로 고침**으로 나타납니다.

**원인:**

1. 최신 Apple TV 의 메모리도 4GB로 제한됨
2. Apple은 RAM과 VRAM을 공유하므로 4K TV에서는 메모리 소비가 심함
3. tvOS 26 자체 효과가 메모리 소비 원인
4. 웹페이지에서 데스크톱 처럼 브라우저를 인식할때 메모리가 폭발적으로 늘어남 (자체 엔진 버전이 시스템 엔진 버전보다 메모리 사용량이 높음)
5. 이 앱은 자체 제어를 통해서 타 앱을 종료시키지 않음

**해결책:**

1. 백그라운드 앱을 종료
2. 기기 재시동
3. tvOS 26 설정에서 시각효과 축소
4. 비 MSE 사이트에서 강제 종료가 잦으면 시스템 엔진으로 전환(**糖葫芦Browser** 설정에서 WebKit 선택 또는 **糖葫芦浏览器** 사용)
5. 신형 Apple TV 업그레이드 고려

## 자주 묻는 질문 (FAQ)

### Q1: TestFlight 버전과 App Store 정식 버전의 차이는 무엇인가요?
* **TestFlight 버전**은 실험적 전체 브라우저 기능을 제공하지만 Apple 정책상 90일마다 베타 갱신이 필요합니다.
* **App Store 정식 버전**([糖葫芦投屏](https://apps.apple.com/app/id6756602456) / [糖葫芦TV](https://apps.apple.com/app/id6757523851))은 만료 기한 없이 자동 업데이트를 지원하며 각각 무선 캐스팅과 고속 IPTV/M3U 재생에 최적화되어 있습니다.

## 릴리즈 노트

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Telegram 그룹

- <https://t.me/tanghulutvos>

<p align="center">
  <img alt="Telegram Group" src="screenshot/telegram_icon.png" />
</p>

## 감사한 분들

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
