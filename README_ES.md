# Navegador Tanghulu (Tanghulu Browser)

[![TestFlight Tanghulu Browser](https://img.shields.io/badge/TestFlight-Tanghulu%20Browser%20%28Motor%20Propio%29-FF6B35?logo=apple&logoColor=white)](https://testflight.apple.com/join/8Q5QZA5s)
[![TestFlight Motor del Sistema](https://img.shields.io/badge/TestFlight-Motor%20del%20Sistema-blue?logo=apple&logoColor=white)](https://testflight.apple.com/join/WpRhUUyp)
[![TestFlight Control Remoto](https://img.shields.io/badge/TestFlight-Control%20Remoto%20%28iOS%2FWatch%29-green?logo=apple&logoColor=white)](https://testflight.apple.com/join/uZz9NZz4)
[![App Store Tanghulu Cast](https://img.shields.io/badge/App%20Store-Tanghulu%20Cast-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6756602456)
[![App Store Tanghulu TV](https://img.shields.io/badge/App%20Store-Tanghulu%20TV-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6757523851)
[![Platform](https://img.shields.io/badge/Plataforma-tvOS%20%7C%20Android%20TV-lightgrey?logo=apple)](https://developer.apple.com/tvos/)
[![License](https://img.shields.io/badge/Licencia-Código%20Cerrado-red)](https://github.com/never88gone/HSBTVBrowser)
[![Telegram](https://img.shields.io/badge/Telegram-Unirse-blue?logo=telegram)](https://t.me/tanghulutvos)

[简体中文](README_ZH.md) | [English](README.md) | [Türkçe](README_TR.md) | [Français](README_FR.md) | [日本語](README_JA.md) | [한국어](README_KO.md) | **Español**

<p align="center">
  <img alt="Tanghulu" src="screenshot/Logo.png"/>
</p>

---

## 🌟 Características Clave e Introducción

**Tanghulu Browser** es un **navegador web y herramienta de reproducción de video con todas las funciones, profundamente adaptado para Apple TV (tvOS)**. Redefinimos la interacción en pantallas grandes para ofrecer una experiencia de navegación fluida e intuitiva, optimizada para el control remoto de Apple TV.

* 📺 **Streaming en Gran Pantalla**: Disfruta de videos en **TikTok, Douyin, Tencent Video, Youku, Bilibili** y más, directamente en tu Apple TV.
* 🖱️ **Gestos de Control Remoto Optimizados**: Soporta cuatro modos especiales de control—**Clic, Desplazamiento, Táctil y Arrastre**—para resolver cualquier problema de precisión en navegadores de TV.
* ⚙️ **Scripts Personalizados Avanzados**: El **Gestor de Scripts JS** integrado permite subir archivos JS locales para automatizar inicios de sesión, ajustes de pantalla completa y más.
* 🧭 **Innovaciones y Tecnologías del Futuro**: ¡Desarrollando navegación por voz inteligente mediante IA, traducción de subtítulos de video en tiempo real y optimización del motor WebKit!

> 💡 **Si este proyecto te resulta útil, ¡dale una estrella 🌟 en la esquina superior derecha para apoyarnos! Tu apoyo es nuestra mayor motivación.**
> 
> 📌 Debido a las políticas de Apple, este proyecto probablemente seguirá siendo de código cerrado. ¡Únete a nuestro [Grupo de Telegram](https://t.me/tanghulutvos) para obtener versiones beta y novedades!


---

## 🗺️ Hoja de Ruta del Proyecto (Roadmap)

Estamos avanzando rápidamente para expandir las fronteras de Tanghulu Browser, incluyendo la integración profunda de modelos de lenguaje (LLM), control por IA y más. ¡Lee nuestra [**Hoja de Ruta / Planes Futuros**](roadmap.md) para explorar lo que viene!

---

## URLs de TestFlight

Actualmente están disponibles dos ediciones TestFlight del navegador para tvOS y la aplicación complementaria de control remoto:

| Aplicación | URL de TestFlight | Motor | Diferencias y uso recomendado |
| :--- | :--- | :--- | :--- |
| **糖葫芦Browser** (Recomendado) | <https://testflight.apple.com/join/8Q5QZA5s> | **Motor propio** | Impulsado por nuestro motor de navegador propio con soporte para MSE y WASM. Permite reproducir **iQIYI, CCTV en vivo, Migu Video** y otros sitios de streaming MSE directamente en Apple TV. Más potente, aunque con un mayor tamaño de app y consumo de memoria (**se cierra inesperadamente si supera el límite de memoria**). |
| **糖葫芦浏览器** | <https://testflight.apple.com/join/WpRhUUyp> | **Motor web del sistema** | Utiliza el motor web integrado de tvOS. Ligero, bajo consumo de memoria y amplia compatibilidad con `tvOS 15.6+`. Ideal para **Douyin, Tencent Video, Youku, Bilibili, TikTok, YouTube**, etc. (**muestra pantalla blanca o recarga si supera el límite de memoria**), pero no puede reproducir flujos MSE debido a las limitaciones de tvOS. |
| **Control Remoto Tanghulu** (Complemento) | <https://testflight.apple.com/join/uZz9NZz4> | Complemento iOS / Watch | Escanea el código QR del televisor para emparejar (compatible con navegadores tvOS y Android TV). Incluye panel táctil multitáctil estilo MacBook, sincronización de progreso y traducción IA ([Repositorio de código abierto](https://github.com/never88gone/HSBRemoteBrowserTV)). |

> 💡 **¿Cuál elegir?** Instala **糖葫芦Browser (Motor propio)** si necesitas ver **CCTV en vivo, iQIYI, Migu Video** u otros sitios MSE; mantén **糖葫芦浏览器 (Motor del sistema)** si prefieres un menor consumo de memoria en dispositivos más antiguos. Ambas aplicaciones pueden instalarse juntas en Apple TV.

---

## 📱 Versiones en App Store (Sin caducidad de 90 días)

Además de las compilaciones gratuitas en TestFlight, publicamos aplicaciones oficiales para tvOS en la App Store, **sin límite de 90 días**, con actualizaciones automáticas y apoyo directo al desarrollo del proyecto:

| Aplicación | Enlace App Store | Precio | Enfoque y uso principal |
| :--- | :--- | :--- | :--- |
| **糖葫芦投屏 (Tanghulu Cast)** | <https://apps.apple.com/app/id6756602456> | Gratis / **$1.99/año** | Receptor universal **DLNA y HTTP** para Apple TV: escanea un código QR desde el móvil para enviar videos o enlaces a la pantalla grande ([Repositorio](https://github.com/never88gone/HSBTVGithubAppStore)). |
| **糖葫芦TV (Tanghulu TV)** | <https://apps.apple.com/app/id6757523851> | **$4.99 Pago único** | Reproductor **IPTV / M3U / EPG** de alto rendimiento para tvOS: filtra enlaces caídos en milisegundos e incluye soporte completo de guía EPG y control remoto. |

## Instrucciones de Uso

1. Haz doble clic en **[Reproducir/Pausar]** para mostrar un menú avanzado con más opciones
2. Mantén presionado **[Reproducir/Pausar]** para abrir el reproductor en pantalla completa directamente
3. Haz clic en **[Reproducir/Pausar]** para reproducir o pausar el video
4. Haz clic en **[Menú]** para regresar, o salir si estás en la página principal
5. Haz clic en los botones **[Izquierda/Derecha]** para avanzar/retroceder, o desliza hacia la izquierda/derecha (debe activarse en configuración)
6. Haz clic en los botones **[Arriba/Abajo]** para desplazarte, o en algunas webs para ir al video anterior/siguiente
7. Haz doble clic en el área táctil para cambiar entre el Modo de Cursor / Modo de Desplazamiento / Modo Táctil / Modo de Arrastre:
   - **Modo de Clic**: Se muestra el cursor y puedes hacer clic. Para las páginas con iframes, puedes mantener el botón presionado en el iframe para abrirlo en otra ventana
   - **Modo de Desplazamiento**: Desplázate hacia arriba o abajo en la página
   - **Modo Táctil**: Excelente para botones donde el cursor no funciona bien
   - **Modo de Arrastre**: Mantén pulsado para arrastrar los elementos deseados
8. **Nota**: Durante la reproducción, el sistema toma control del botón de Reproducir/Pausar. El primer clic solo congelará la reproducción

## Inicio

Nota: La página de inicio podría mostrar un reloj en pantalla para evitar las duras políticas de revisión de Apple. Puedes hacer doble clic en el botón de reproducción en ese momento para acceder al inicio.

Actualmente sirve como una herramienta simple: inserta el link de la URL que quieres abrir.

<p align="center">
  <img alt="Tanghulu Inicio" src="screenshot/home.png" />
</p>

## Favoritos

Las páginas marcadas se mostrarán aquí.

## Historial

Tu historial saldrá aquí.

## Configuración

Configuraciones sobre la aplicación se muestran aquí.

<p align="center">
  <img alt="Tanghulu Configuración" src="screenshot/setting.png" />
</p>

## Navegador

Tomando a Douyin por ejemplo, puedes acceder a él de forma remota para controlar y usar la app.

<p align="center">
  <img alt="Tanghulu Navegador" src="screenshot/browser.png" />
</p>

La posición y la reproducción se pueden visualizar muy cómodamente a través de los atajos y botones.

<p align="center">
  <img alt="Video Playback Progress" src="screenshot/videoplayprocess.png" />
</p>

<p align="center">
  <img alt="Efecto CAptcha" src="screenshot/验证码拖动效果.gif" />
</p>

## Características Personalizadas

Puedes subir archivos de JS para conseguir personalización avanzada.

### Gestor de Scripts

Mediante la herramienta nativa, gestionas código de JS.

<p align="center">
  <img alt="Script Manager" src="screenshot/scriptmanager.png" />
</p>

### Configuración de Sitios Web

Puedes asignar configuraciones únicas según cada sitio web que visites:

- **Pantalla Completa Personalizada**
- **Salir Pantalla Completa**
- **Después de Cargar**

<p align="center">
  <img alt="Website Settings" src="screenshot/douyinsetting.png" />
</p>

### Botones Personalizados

Añade los botones y opciones extras sobre la interfaz para lanzar eventos rápidos de JS.

<p align="center">
  <img alt="Custom Buttons" src="screenshot/custombtn.gif" />
</p>

### Auto-Ejecución de Scripts

Para cosas como auto-logins y rutinas pesadas, automatízalo de una sola vez.

<p align="center">
  <img alt="Script Auto-Execution" src="screenshot/自动脚本_final.gif" />
</p>

## Problemas Conocidos

1. **Conflictos Reproducción**: Cuando se reproduce un video, el sistema intercepta el botón Reproducir/Pausar (también puedes usar la app complementaria **Control Remoto Tanghulu**).

> 💡 **Consejo**: La limitación MSE de la edición con motor del sistema ya está resuelta en **糖葫芦Browser** con motor propio (<https://testflight.apple.com/join/8Q5QZA5s>). La mayoría de los `iframe` integrados también funcionan mediante los modos **Clic Forzado / Clic Nativo** (o pulsación larga en modo Clic para abrir en una ventana nueva). Si algún `iframe` estrictamente aislado no responde, prueba a cambiar de modo de clic o abrirlo en una ventana nueva.

## Notas Importantes

### Sobre la Escasez de Memoria

El comportamiento al superar el límite de memoria de tvOS varía según el motor:

- **糖葫芦Browser (Motor propio)**: al ejecutarse en el proceso principal de la app, superar el límite de memoria **provoca el cierre inesperado (crash) de la aplicación**.
- **糖葫芦浏览器 (Motor del sistema)**: el motor web del sistema renderiza en un proceso independiente, por lo que al agotar la memoria suele mostrarse **una pantalla en blanco o recargas frecuentes**.

**Motivos:**

1. Incluso el Apple TV más reciente solo dispone de 4 GB de memoria compartida entre RAM y VRAM (4K).
2. Los efectos visuales de vidrio líquido de tvOS 26 consumen mucha memoria.
3. Los navegadores, especialmente en modo escritorio, consumen gran cantidad de memoria. El motor propio utiliza más memoria que el motor del sistema por admitir más funciones web modernas.
4. La app no cierra forzosamente otras aplicaciones en segundo plano.

**Soluciones:**

1. Cierra otras apps en segundo plano.
2. Reinicia el dispositivo.
3. Desactiva el efecto de vidrio dinámico en los ajustes de tvOS 26.
4. Para sitios sin MSE, cambia al motor del sistema (WebKit en los ajustes de **糖葫芦Browser** o usa **糖葫芦浏览器**).
5. Actualiza a un modelo más reciente de Apple TV.

## Preguntas Frecuentes (FAQ)

### P1: ¿Cuál es la diferencia entre TestFlight y las versiones de App Store?
* **TestFlight** ofrece funciones experimentales completas de navegador, pero caduca cada 90 días según las normas de Apple.
* **App Store** ([Tanghulu Cast](https://apps.apple.com/app/id6756602456) y [Tanghulu TV](https://apps.apple.com/app/id6757523851)) no caduca, recibe actualizaciones automáticas y se especializa en envío inalámbrico DLNA/HTTP y reproducción IPTV/M3U respectivamente.

## Registro de Cambios

- [releases.md](https://github.com/never88gone/HSBTVBrowser/blob/main/releases.md?plain=1)

## Grupo de Telegram

- <https://t.me/tanghulutvos>

<p align="center">
  <img alt="Telegram Group" src="screenshot/telegram_icon.png" />
</p>

## Agradecimientos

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
