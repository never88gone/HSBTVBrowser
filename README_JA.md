# 糖葫芦ブラウザ (Tanghulu Browser)

[![TestFlight 糖葫芦Browser](https://img.shields.io/badge/TestFlight-糖葫芦Browser_%28独自エンジン%29-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight 糖葫芦浏览器](https://img.shields.io/badge/TestFlight-糖葫芦浏览器_%28システムエンジン%29-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight 糖葫芦リモコン](https://img.shields.io/badge/TestFlight-リモコン_%28iOS%2FWatch%29-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store 糖葫芦投屏](https://img.shields.io/badge/App%20Store-糖葫芦投屏-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store 糖葫芦TV](https://img.shields.io/badge/App%20Store-糖葫芦TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/プラットフォーム-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/ライセンス-クローズドソース-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-参加する-blue?logo=telegram)](https://t.me/tanghulutvos)

[简体中文](README_ZH.md) | [English](README.md) | [Türkçe](README_TR.md) | [Français](README_FR.md) | **日本語** | [한국어](README_KO.md) | [Español](README_ES.md)

<p align="center">
  <img alt="Tanghulu" src="screenshot/Logo.png"/>
</p>

---

## 🌟 主な特徴と紹介

**糖葫芦ブラウザ (Tanghulu Browser)** は、**Apple TV (tvOS) 向けにディープにカスタマイズされた多機能ウェブブラウザおよび動画再生ツール**です。大画面テレビでのブラウジング体験を再定義し、Apple TV リモコンに最適化された直感的でスムーズな操作性を提供します。

* 📺 **大画面での快適なストリーミング**：Apple TV 上で **TikTok、Douyin (抖音)、Tencent Video (騰訊視頻)、Youku (優酷)、Bilibili** などの主要な動画プラットフォームを直接快適に楽しめます。
* 🖱️ **リモコンに最適化されたジェスチャー**：**クリック、スクロール、タッチ、ドラッグ** の 4 つの専用コントロールモードをサポートし、テレビ用ブラウザでの精度の低い操作問題を完璧に解決します。
* ⚙️ **高度なカスタムスクリプト**：強力な **JavaScript スクリプトマネージャー** を内蔵。ローカルから JS ファイルをアップロードして実行することで、自動ログインやカスタムフルスクリーンなどを簡単に実現できます。
* 🧭 **未来の体験を探索**：大画面でのスマートな音声コントロール、リアルタイムの AI 動画字幕翻訳、独自の WebKit カーネル移植など、複数の最先端技術の開発を積極的に進めています！

> 💡 **もしこのプロジェクトがお役に立ちましたら、右上の Star 🌟 ボタンをクリックしてサポートをお願いします！皆様の応援が継続的な開発の最大の原動力です！**
> 
> 📌 Appleのポリシー制限により、本プロジェクトはクローズドソースのままとなる可能性が高いです。ベータ版や最新情報については、[Telegram グループ](https://t.me/tanghulutvos) にご参加ください！


---

## 🗺️ プロジェクト開発ロードマップ (Roadmap)

現在、大言語モデル (LLM) のディープな統合や、デバイスローカルでの AI リモコン連携など、本プロジェクトの次世代機能を急速に拡張しています。今後の詳細な予定については、[**Roadmap / 開発ロードマップ**](roadmap.md) をぜひご覧ください！

---

## TestFlight URL

現在、2種類の tvOS ブラウザ TestFlight 版およびコンパニオンリモコンアプリを公開しています：

| アプリ名 | TestFlight URL | エンジン種別 | 主な違いと推奨用途 |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser**（推奨） | <https://testflight.apple.com/join/8Q5QZA5s> | **自社開発ブラウザエンジン** | 自社開発のブラウザエンジンを採用し、MSE・WASM などの最新 Web 機能に対応。Apple TV 上で **iQIYI、CCTV ライブ、Migu Video** などの MSE 動画サイトを直接再生できます。高機能ですが、アプリサイズとメモリ使用量はやや大きくなります（**メモリ上限を超えると直接クラッシュします**）。 |
| **糖葫芦浏览器** | <https://testflight.apple.com/join/WpRhUUyp> | **システム Web エンジン** | tvOS 標準のシステムエンジンを使用。軽量・低メモリ消費で `tvOS 15.6+` に幅広く対応しています。**Douyin、Tencent Video、Youku、Bilibili、TikTok、YouTube** などの非 MSE サイトに最適ですが（**メモリ上限を超えると通常は白い画面や自動再読み込みになります**）、システムの制限により MSE 動画は再生できません。 |
| **糖葫芦リモコン**（コンパニオン） | <https://testflight.apple.com/join/uZz9NZz4> | iOS / Watch コンパニオン | TV 側の QR コードをスキャンしてペアリング（tvOS・Android TV 両対応）。MacBook 風マルチタッチトラックパッド、再生進捗同期、AI 翻訳連携に対応しています（[オープンソースリポジトリ](https://github.com/never88gone/HSBRemoteBrowserTV)）。 |

> 💡 **どちらを選ぶべきか**：**CCTV ライブ、iQIYI、Migu Video** などの MSE 動画サイトを視聴する場合は **糖葫芦Browser（自社開発エンジン版）** を、古い端末や低メモリ・軽量な動作を重視する場合は **糖葫芦浏览器（システムエンジン版）** をご利用ください。両アプリは Apple TV に同時インストール可能です。

---

## 📱 App Store 正式版（TestFlight 90日制限なし）

無料の TestFlight ベータ版に加え、App Store にて公式の tvOS 関連アプリも公開しています。**90 日ごとの再インストール不要・自動アップデート対応**で、本プロジェクトの継続開発を応援いただけます：

| アプリ名 | App Store URL | 価格 | 主な機能と用途 |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏 (Tanghulu Cast)** | <https://apps.apple.com/app/id6756602456> | 無料 / **$1.99/年** | Apple TV 向け **DLNA / HTTP ワイヤレスキャスト受信ツール**：スマホで QR コードを読み取るだけで、動画リンクやローカルメディアを大画面へ送信できます（[リポジトリ](https://github.com/never88gone/HSBTVGithubAppStore)）。 |
| **糖葫芦TV (Tanghulu TV)** | <https://apps.apple.com/app/id6757523851> | **$4.99 買い切り** | tvOS 向け高性能 **IPTV / M3U / EPG プレーヤー**：M3U/M3U8 プレイリストの無効リンクをミリ秒単位で自動除外し、EPG 番組表と快適なリモコン操作に対応。 |

## 操作方法

1. **【再生/一時停止】**をダブルクリックすると、詳細メニューが表示されます
2. **【再生/一時停止】**を長押しすると、プレーヤーを直接フルスクリーンで開きます
3. **【再生/一時停止】**をクリックすると、ビデオの再生/一時停止をコントロールします
4. **【メニュー】**をクリックすると前に戻る、またはルートページで終了します
5. **【左右方向】**をクリックしてビデオの早送り/巻き戻し、またはタッチエリアで左右にスワイプします（設定で有効にする必要があります）
6. **【上下方向】**をクリックしてページをスクロール、または一部のWebサイトで前/次のビデオに移動します
7. タッチ領域をダブルクリックして、カーソルモード / スクロールモード / タッチモード / ドラッグモード を切り替えます：
   - **クリックモード**: カーソルがページに表示され、ページをクリックできます。iframeのページでは、iframe領域を長押しして新しいウィンドウで開けます
   - **スクロールモード**: 上下スワイプや上下ボタンを使用してページをスクロールします
   - **タッチモード**: ボタンなどがクリックできない場合に使います。マウスダウン/マウスアップによるクリックが可能です
   - **ドラッグモード**: 長押しでドラッグする要素を選択し、要素を移動させます
8. **注意**: 動画再生中は【再生/一時停止】ボタンがシステムに乗っ取られます。最初のクリックで動画を一時停止させる必要があります。

## ホーム

注意：Appleの審査を回避するため、ホームページに時計が表示されることがあります。時計が表示された場合、再生ボタンをダブルクリックすると実際のホームページにアクセスできます。

現在は入力したURLのページに移動する機能のみがあります。

<p align="center">
  <img alt="Tanghulu ホーム" src="screenshot/home.png" />
</p>

## お気に入り

ブックマークされたページがここに表示されます。

## 履歴

閲覧履歴がここに表示されます。

## 設定

アプリ関連の設定が表示されます。

<p align="center">
  <img alt="Tanghulu 設定" src="screenshot/setting.png" />
</p>

## ブラウザ機能

Douyinを例に挙げます。ホームページからDouyinにアクセスし、トラックパッドを使ってマウスの位置をコントロールできます。再生ボタンをダブルクリックすると高度なメニューが表示されます。上下ボタンで前後のビデオへ移動可能です。

<p align="center">
  <img alt="Tanghulu ブラウザ" src="screenshot/browser.png" />
</p>

動画再生中は、左右のボタンで再生進捗を表示・調整できます。プログレスバーはページ上部に表示されます。

<p align="center">
  <img alt="Video Playback Progress" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="CAPTCHA ドラッグエフェクト" src="screenshot/验证码拖动效果.gif" />
</p>

## カスタム機能

提供するローカルのJavaScriptファイルをアプリにアップロードして、高度なカスタム機能を実装できます。

### スクリプトマネージャー

独自のJSスクリプトをアップロードし、管理することができます。

<p align="center">
  <img alt="Script Manager" src="screenshot/scriptmanager.png" />
</p>

### サイト設定

Webサイト設定では、以下のタイミングでスクリプトが実行されるように設定できます：

- **カスタムフルスクリーン**: フルスクリーンに入るとき
- **フルスクリーン終了時**: フルスクリーンから出るとき
- **ロード完了後**: ページ読み込み完了時

<p align="center">
  <img alt="Website Settings" src="screenshot/douyinsetting.png" />
</p>

### カスタムボタン

高度なメニューで、クリック時に指定したJSスクリプトを実行するカスタムボタンを追加できます。

<p align="center">
  <img alt="Custom Buttons" src="screenshot/custombtn.gif" />
</p>

### スクリプトの自動実行

自動ログインなどの自動操作を実現するスクリプトを作成できます。

<p align="center">
  <img alt="Script Auto-Execution" src="screenshot/自动脚本_final.gif" />
</p>

## 既知の問題

短期的に解決できないバグ：

1. **再生制御の競合**: 動画再生時は、再生/一時停止ボタンがシステムにインターセプトされます（コンパニオンの **糖葫芦リモコン** アプリでの操作もおすすめです）。

> 💡 **ヒント**: システムエンジン版における MSE 再生制限は、自社開発エンジン版の **糖葫芦Browser**（<https://testflight.apple.com/join/8Q5QZA5s>）で解決済みです。一般的な埋め込み `iframe` も **強力クリック / ネイティブクリックモード** での操作に対応しています（クリックモードで長押しして新しいウィンドウで開くことも可能です）。厳格に隔離された一部の `iframe` が反応しない場合は、クリックモードを切り替えるか新しいウィンドウで開いてお試しください。

## 重要な注意事項

### メモリ不足問題

tvOS のメモリ上限を超えたときの挙動はエンジンごとに異なります。

- **糖葫芦Browser（自社開発エンジン版）**：アプリ本体と同じプロセスで動作するため、メモリ上限を超えると **アプリが直接クラッシュ（強制終了）** します。
- **糖葫芦浏览器（システムエンジン版）**：描画処理が別プロセスで動作するため、メモリ上限を超えると通常は **白い画面や頻繁な自動再読み込み** になります。

**理由:**

1. Apple TVのメモリは最新モデルでも4GBと限られています。
2. RAMとVRAMが共有されているため、4KではVRAMが多くのメモリを占有します。
3. tvOS 26の流体ガラス効果は大量のメモリを消費します。
4. デスクトップサイトをシミュレートするとブラウザは非常に多くのメモリを必要とします。自社開発エンジン版はシステムエンジン版よりメモリ使用量が高くなります。
5. どちらのバージョンも他のバックグラウンドアプリを強制終了しません。

**解決策:**

1. バックグラウンドの他のアプリを終了する
2. デバイスを再起動する
3. 設定でガラスエフェクトをオフにする
4. 非 MSE サイトでクラッシュする場合はシステムエンジンに切り替える（**糖葫芦Browser** の設定で WebKit を選択、または **糖葫芦浏览器** を利用）
5. 新しいApple TVモデルにアップグレードする

## よくある質問 (FAQ)

### Q1: TestFlight 版と App Store 正式版の違いは何ですか？
* **TestFlight 版**は実験的なフル機能ブラウザを提供しますが、Apple の仕様により 90 日ごとにテスト更新が必要です。
* **App Store 正式版**（[糖葫芦投屏](https://apps.apple.com/app/id6756602456) / [糖葫芦TV](https://apps.apple.com/app/id6757523851)）は有効期限がなく自動アップデートに対応し、それぞれワイヤレスキャスト受信と高速 IPTV/M3U 再生に特化しています。

## 変更履歴

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Telegram グループ

- <https://t.me/tanghulutvos>

<p align="center">
  <img alt="Telegram Group" src="screenshot/telegram_icon.png" />
</p>

## 謝辞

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
