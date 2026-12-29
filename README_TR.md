# Tanghulu Tarayıcı (Tanghulu Browser)

[![TestFlight Tanghulu Browser](https://img.shields.io/badge/TestFlight-Tanghulu%20Browser%20%28Özel%20Motor%29-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight Sistem Motoru](https://img.shields.io/badge/TestFlight-Sistem%20Motoru%20Sürümü-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight Kumanda](https://img.shields.io/badge/TestFlight-Kumanda%20%28iOS%2FWatch%29-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store Tanghulu Cast](https://img.shields.io/badge/App%20Store-Tanghulu%20Cast-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store Tanghulu TV](https://img.shields.io/badge/App%20Store-Tanghulu%20TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/Platform-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/Lisans-Kapalı%20Kaynak-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-Gruba%20Katıl-blue?logo=telegram)](https://t.me/tanghulutvos)

[简体中文](README_ZH.md) | [English](README.md) | **Türkçe** | [Français](README_FR.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | [Español](README_ES.md)

<p align="center">
  <img alt="Tanghulu" src="screenshot/Logo.png"/>
</p>

---

## 🌟 Ana Özellikler & Giriş

**Tanghulu Browser**, **Apple TV (tvOS) için derinlemesine özelleştirilmiş, tam özellikli bir web tarayıcısı ve video oynatma aracıdır**. Apple TV kumandası için optimize edilmiş son derece pürüzsüz ve sezgisel bir tarama deneyimi sunarak büyük ekran etkileşimini yeniden tanımlıyoruz.

* 📺 **Büyük Ekranda Akış Keyfi**: Apple TV'nizde doğrudan **TikTok, Douyin, YouTube, Tencent Video, Bilibili** ve daha fazlasında sorunsuzca video izleyin.
* 🖱️ **Optimize Edilmiş Kumanda Hareketleri**: TV tarayıcılarındaki hassasiyet ve giriş zorluklarını çözmek için dört özel kontrol modunu (**Tıklama, Kaydırma, Dokunma ve Sürükleme**) destekler.
* ⚙️ **Gelişmiş Özel Script Desteği**: Yerleşik **JavaScript Script Yöneticisi**, otomatik girişler ve özelleştirilmiş tam ekran ayarlamaları gibi görevleri yürütmek için yerel JS dosyaları yüklemenize olanak tanır.
* 🧭 **Geleceğe Yönelik Teknolojiler**: Yapay zekaya dayalı sesli navigasyon, gerçek zamanlı AI video altyazı çevirileri ve özel WebKit çalışma zamanı optimizasyonları gibi yeni nesil özellikleri aktif olarak geliştiriyoruz!

> 💡 **Bu projeyi yararlı bulduysanız, desteğinizi göstermek için lütfen sağ üst köşedeki Star 🌟 düğmesine tıklayın! Desteğiniz en büyük motivasyon kaynağımızdır.**
> 
> 📌 Apple ekosistemi politika kısıtlamaları nedeniyle bu depo muhtemelen kapalı kaynak olarak kalacaktır. Beta güncellemelerini almak için [Telegram Grubumuza](https://t.me/tanghulutvos) katılın!


---

## 🗺️ Proje Yol Haritası (Roadmap)

Derin LLM entegrasyonları, cihaz içi yapay zeka uzaktan sinerjisi ve yeni nesil TV deneyimleri dahil olmak üzere Tanghulu Browser'ın sınırlarını genişletmek için hızla ilerliyoruz. Gelecekte neler olacağını keşfetmek için lütfen [**Yol Haritamızı / Gelecek Planlarımızı**](roadmap.md) okuyun!

---

## TestFlight Bağlantıları

Şu anda iki tvOS tarayıcı TestFlight sürümü ve yardımcı kumanda uygulaması mevcuttur:

| Uygulama | TestFlight Bağlantısı | Motor | Farklar ve Kullanım Alanları |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser** (Önerilen) | <https://testflight.apple.com/join/8Q5QZA5s> | **Kendi Geliştirdiğimiz Özel Motor** | MSE ve WASM destekli kendi geliştirdiğimiz tarayıcı motoruyla çalışır. Apple TV'de **iQIYI, CCTV Canlı, Migu Video** ve diğer MSE tabanlı video sitelerini doğrudan oynatabilir. Daha güçlüdür, ancak uygulama boyutu ve bellek kullanımı daha yüksektir (**bellek sınırı aşılırsa uygulama doğrudan çöker**). |
| **糖葫芦浏览器** | <https://testflight.apple.com/join/WpRhUUyp> | **Sistem Web Motoru** | tvOS'un yerleşik sistem web motorunu kullanır. Hafiftir, düşük bellek kullanır ve `tvOS 15.6+` ile geniş uyumluluk sunar. **Douyin, Tencent Video, Youku, Bilibili, TikTok, YouTube** gibi MSE olmayan siteler için idealdir (**bellek sınırı aşılırsa genellikle beyaz ekran veya otomatik yenileme görülür**); tvOS sistem kısıtlamaları nedeniyle MSE videolarını oynatamaz. |
| **Tanghulu Kumanda** (Yardımcı) | <https://testflight.apple.com/join/uZz9NZz4> | iOS / Watch Yardımcı | TV'deki QR kodu tarayarak eşleştirin (hem tvOS hem de Android TV tarayıcılarını destekler). MacBook tarzı çoklu dokunmatik yüzey, oynatma ilerleme senkronizasyonu ve yapay zeka çeviri desteği sunar ([Açık Kaynak Depo](https://github.com/never88gone/HSBRemoteBrowserTV)). |

> 💡 **Hangisini seçmeliyim?** **CCTV Canlı, iQIYI, Migu Video** veya diğer MSE video sitelerini izlemek için **糖葫芦Browser (Özel Motor)** sürümünü yükleyin; daha eski cihazlarda daha düşük bellek tüketimi istiyorsanız **糖葫芦浏览器 (Sistem Motoru)** sürümünü tercih edebilirsiniz. Her iki uygulama Apple TV'ye yan yana kurulabilir.

---

## 📱 App Store Sürümleri (90 Günlük Süre Sınırı Yok)

Ücretsiz TestFlight sürümlerine ek olarak, App Store'da resmi tvOS uygulamalarımız da yayındadır—**90 günlük beta süresi dolmadan** otomatik güncellemeler alır ve projenin geliştirilmesine destek olabilirsiniz:

| Uygulama | App Store Bağlantısı | Fiyat | Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏 (Tanghulu Cast)** | <https://apps.apple.com/app/id6756602456> | Ücretsiz / **$1.99/yıl** | Apple TV için **DLNA ve HTTP kablosuz yayın alıcısı**: telefonunuzdan QR kod tarayarak videoları büyük ekrana aktarın ([Depo](https://github.com/never88gone/HSBTVGithubAppStore)). |
| **糖葫芦TV (Tanghulu TV)** | <https://apps.apple.com/app/id6757523851> | **$4.99 Tek Seferlik** | tvOS için yüksek performanslı **IPTV / M3U / EPG oynatıcı**: bozuk bağlantıları milisaniyeler içinde eler ve tam EPG rehberi sunar. |

## Kullanım Talimatları

1. Daha fazla seçenek içeren gelişmiş bir menüyü görüntülemek için **[Oynat/Duraklat]** düğmesine çift tıklayın
2. Oynatıcıyı tam ekran modunda doğrudan açmak için **[Oynat/Duraklat]** düğmesine uzun basın
3. Videoyu oynatmak/duraklatmak için **[Oynat/Duraklat]** düğmesine tıklayın
4. Geri gitmek veya kök sayfadayken çıkmak için **[Menü]** düğmesine tıklayın
5. Videoyu hızlı ileri/geri sarmak için **[Sol/Sağ]** düğmelerine tıklayın veya dokunmatik alanda sola/sağa kaydırın (ayarlardan etkinleştirilmesi gerekir)
6. Sayfayı kaydırmak veya bazı web sitelerinde önceki/sonraki videoya gitmek için **[Yukarı/Aşağı]** düğmelerine tıklayın
7. İmleç modu / kaydırma modu / dokunma modu / sürükleme modu arasında geçiş yapmak için dokunmatik alana çift tıklayın:
   - **Tıklama Modu**: İmleç sayfada görüntülenir, dokunmatik alana tıklamak sayfa tıklama olaylarını tetikler. iframe kullanan sayfalar için, yeni bir pencerede açmak üzere iframe alanına uzun basabilirsiniz.
   - **Kaydırma Modu**: Dokunmatik alanda yukarı/aşağı kaydırarak veya yukarı/aşağı düğmelerine tıklayarak sayfayı kaydırın
   - **Dokunma Modu**: Dokunmatik alan tıklamaları, tıklamaları uygulamak için mousedown/mouseup kullanır. Tıklama modunda tıklanamayan düğmeler veya CAPTCHA sayfaları için bu modu kullanın. Kaydırma mousemove uygular, belirli öğeleri görüntülemek için fare hareketi gerektiren sayfalar için kullanışlıdır
   - **Sürükleme Modu**: Sürüklemek için bir öğe seçmek üzere dokunmatik alana uzun basın, ardından sürükleyin
8. **Not**: Geçerli web sayfası bir video oynatıyorsa, **[Oynat/Duraklat]** sistem tarafından yakalanır. İlk tıklama videoyu duraklatacak ve uzun basma / çift tıklama işlemleri başka bir eylem gerektirecektir

## Ana Sayfa

Not: Apple'ın incelemesinden kaçınmak için ana sayfa bir saat gösterebilir. Saat görüntülendiğinde, gerçek ana sayfaya erişmek için oynat düğmesine çift tıklayın.

Şu anda sadece bir araç var: ilgili web sayfasına gitmek için bir URL girin.

<p align="center">
  <img alt="Tanghulu Ana Sayfa" src="screenshot/home.png" />
</p>

## Favoriler

Yer işareti eklenmiş sayfalar burada görüntülenecektir.

## Geçmiş

Tarama geçmişi burada görüntülenecektir.

## Ayarlar

Uygulamayla ilgili ayarlar burada görüntülenir.

<p align="center">
  <img alt="Tanghulu Ayarlar" src="screenshot/setting.png" />
</p>

## Tarayıcı

Örnek olarak Douyin'i kullanırsak, ana sayfadan Douyin'e erişebilir ve izleme dörtgenini kullanarak fare konumunu kontrol edebilirsiniz. Gelişmiş seçenekleri açmak için oynat düğmesine çift tıklayın. Önceki/sonraki videoya gitmek için yukarı/aşağı düğmelerini kullanın.

<p align="center">
  <img alt="Tanghulu Tarayıcı" src="screenshot/browser.png" />
</p>

Geçerli sayfa bir video oynatıyorsa, oynatma ilerlemesini görüntülemek ve ayarlamak için sol/sağ düğmelerini kullanabilirsiniz. İlerleme çubuğu sayfanın üstünde görüntülenir.

<p align="center">
  <img alt="Video Oynatma İlerlemesi" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="CAPTCHA Sürükleme Efekti" src="screenshot/验证码拖动效果.gif" />
</p>

## Özel Özellikler

Gelişmiş özel özellikler uygulamak için yerel JavaScript dosyalarını uygulamaya yükleyebilirsiniz.

### Komut Dosyası Yöneticisi

Komut dosyası yöneticisi aracılığıyla özel JS kod dosyalarını yükleyebilir ve yönetebilirsiniz.

<p align="center">
  <img alt="Komut Dosyası Yöneticisi" src="screenshot/scriptmanager.png" />
</p>

### Web Sitesi Ayarları

Web sitesi ayarlarında, aşağıdaki zamanlarda yürütülmek üzere belirli web siteleri için özel komut dosyaları ayarlayabilirsiniz:

- **Özel Tam Ekran**: Tam ekrana girerken yürüt
- **Tam Ekrandan Çık**: Tam ekrandan çıkarken yürüt
- **Yüklendikten Sonra**: Sayfa yüklemesi tamamlandıktan sonra yürüt

<p align="center">
  <img alt="Web Sitesi Ayarları" src="screenshot/douyinsetting.png" />
</p>

### Özel Düğmeler

Gelişmiş menüde, tıklandığında ilgili JS komut dosyalarını yürüten özel düğmeler ekleyebilirsiniz.

<p align="center">
  <img alt="Özel Düğmeler" src="screenshot/custombtn.gif" />
</p>

### Komut Dosyası Otomatik Yürütme

Otomatik oturum açma, otomatik tıklama ve diğer işlemleri uygulamak için komut dosyaları yazabilirsiniz. Örneğin, Douyin'e otomatik olarak giriş yapmak için bir komut dosyası yazmak.

<p align="center">
  <img alt="Komut Dosyası Otomatik Yürütme" src="screenshot/自动脚本_final.gif" />
</p>

## Bilinen Sorunlar

Kısa vadede çözülemeyen bilinen hatalar:

1. **Oynatma Kontrolü Çatışması**: Sayfada bir video oynatılırken, Oynat/Duraklat düğmesi sistem tarafından yakalanır ve diğer işlevleri kullanmadan önce videoyu duraklatmayı gerektirir (yardımcı **Tanghulu Kumanda** uygulamasını da kullanabilirsiniz)

> 💡 **İpucu**: Sistem motoru sürümündeki MSE video oynatma sınırlaması özel motorlu **糖葫芦Browser** (<https://testflight.apple.com/join/8Q5QZA5s>) sürümünde çözülmüştür. Yaygın gömülü `iframe` etkileşimleri de **Güçlü Tıklama / Yerel Tıklama** modlarıyla desteklenir (veya yeni pencerede açmak için Tıklama Modu'nda uzun basabilirsiniz). Sıkı korumalı bir `iframe` yanıt vermezse tıklama modunu değiştirmeyi veya yeni pencerede açmayı deneyin.

## Önemli Notlar

### Bellek Yetersizliği Sorunları

tvOS bellek sınırı aşıldığında davranış motora göre değişir:

- **糖葫芦Browser (Özel Motor)**: Uygulamanın ana sürecinde çalıştığı için bellek sınırı aşıldığında **uygulama doğrudan çöker (kapanır)**.
- **糖葫芦浏览器 (Sistem Motoru)**: Sayfa işleme ayrı bir süreçte çalıştığı için bellek dolduğunda genellikle **beyaz ekran veya sık yenileme** görülür.

**Nedenler:**

1. En son Apple TV'de sadece 4GB bellek vardır ve daha eski modellerde daha az bellek bulunur
2. Apple'ın belleği RAM ve VRAM arasında paylaşılır. Modern TV'lerin 4K olmasıyla VRAM önemli miktarda bellek tüketir
3. tvOS 26'nın akışkan cam efekti çok fazla bellek tüketir
4. Uygulamalar için mevcut gerçek bellek çok sınırlıdır. Tarayıcılar, özellikle masaüstü ortamını simüle ederken bellek yoğundur. Web sayfaları cihazı bir masaüstü olarak algıladığında, bellek kullanımı daha da agresif hale gelir. Bu sorun kısa vadede tamamen çözülemez
5. Hem sistem motorlu **糖葫芦浏览器** hem de özel motorlu **糖葫芦Browser**, bellek tüketirken diğer arka plan uygulamalarını zorla kapatmaz; diğer uygulamalar fazla bellek kullanıyorsa kullanıcıların bunları manuel olarak kapatması gerekir. Özel motor sürümü daha fazla modern web özelliği sunduğu için bellek kullanımı daha yüksektir

**Çözümler:**

1. Diğer arka plan uygulamalarını kapatın
2. Cihazı yeniden başlatın
3. Apple TV için tvOS 26 ayarlarında dinamik cam efektini devre dışı bırakın
4. MSE olmayan sitelerde çökme yaşanırsa sistem motoruna geçin (**糖葫芦Browser** ayarlarında WebKit seçin veya **糖葫芦浏览器** kullanın)
5. Daha yeni bir Apple TV modeline yükseltin

## Sıkça Sorulan Sorular (FAQ)

### S1: TestFlight sürümleri ile App Store sürümleri arasındaki fark nedir?
* **TestFlight sürümleri** tam deneysel tarayıcı özellikleri sunar ancak Apple kuralları gereği 90 günde bir yenilenmesi gerekir.
* **App Store sürümleri** ([Tanghulu Cast](https://apps.apple.com/app/id6756602456) ve [Tanghulu TV](https://apps.apple.com/app/id6757523851)) süresizdir, otomatik güncellenir ve kablosuz DLNA/HTTP yayın ile yüksek hızlı IPTV/M3U oynatmaya odaklanır.

## Sürüm Notları

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Telegram Grubu

- <https://t.me/tanghulutvos>

<p align="center">
  <img alt="Telegram Grubu" src="screenshot/telegram_icon.png" />
</p>

## Teşekkür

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
