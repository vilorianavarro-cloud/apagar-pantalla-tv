# Apagar Pantalla (Picture Off) para TV con chip MediaTek

App para Android TV / Google TV que **apaga por completo el panel (la retroiluminación) dejando el sonido sonando**, igual que hace el reproductor nativo de algunos televisores ("Medios"). Ideal para **escuchar música o radio con la pantalla totalmente apagada**, ahorrando consumo y vida útil del panel.

**Diseñada para Smart TV Hyundai con chip MediaTek.** A diferencia de poner una imagen negra encima del vídeo (lo que hacen algunas apps, que dejan los LED encendidos), esta app apaga técnicamente la **retroiluminación (los LED del panel)** mediante la función de "panel mute" del chip MediaTek: el hardware corta la luz de fondo mientras el audio y el sistema siguen funcionando. Por eso la pantalla queda completamente negra, sin luz, y consume mucho menos.

Incluye un **servicio de accesibilidad propio**: eliges un botón del control y, desde cualquier app (YouTube, SmartTube, Spotify…), ese botón apaga la pantalla. No necesitas Button Mapper ni ninguna otra app.

> **Probado en un Google TV de marca Hyundai, modelo HYLED6004G (60", fabricado por Changhong), Android 14, chip MediaTek.** Debería funcionar en otros televisores MediaTek que incluyan el servicio `com.mediatek.extservice`.

## Cómo funciona

El reproductor nativo de la TV apaga el panel llamando a `TvPowerManager.setPictureOff(...)`, que internamente se conecta al servicio **exportado** `RenderService.remote` del paquete `com.mediatek.extservice` y ejecuta la transacción AIDL número **58** (`setPictureOff`). Dentro del servicio, esa transacción llama a `SetPanelMute` del HAL de render del chip MediaTek (con `ePanelMuteFlag`), que es lo que **apaga la retroiluminación del panel a nivel de hardware**. Ese servicio está declarado como `exported="true"` sin permiso y no valida al llamador, así que cualquier app puede usarlo.

Esta app tiene dos piezas:

- **`MainActivity`** — pantalla de configuración: activar el servicio de accesibilidad y mapear el botón.
- **`ApagarService`** — un `AccessibilityService` con filtrado de teclas (`FLAG_REQUEST_FILTER_KEY_EVENTS`) que escucha el botón elegido de forma global. Al pulsarlo se conecta a `RenderService.remote` y manda la transacción 58 con `1` (apagar). Mientras está apagado, cualquier tecla envía `0` (encender). El servicio **no lee ni guarda el contenido de la pantalla**, solo el código de la tecla que elijas.

Código: [`app/src/main/java/com/vilo/apagarpantalla/`](app/src/main/java/com/vilo/apagarpantalla/).

## Demo

<!-- Reemplaza la linea de abajo por la URL del video que te da GitHub al arrastrarlo
     (tipo https://github.com/vilorianavarro-cloud/apagar-pantalla-tv/assets/XXXX/xxxx.mp4).
     Dejala SOLA en su propia linea, sin ![]() ni <> , y GitHub la convierte en reproductor. -->
PEGA_AQUI_LA_URL_DEL_VIDEO

## Instalar (usuarios)

### ⬇️ [Descargar APK (última versión)](https://github.com/vilorianavarro-cloud/apagar-pantalla-tv/releases/latest/download/ApagarPantalla.apk)

1. Descarga el `ApagarPantalla.apk` con el botón de arriba (o desde la sección **[Releases](https://github.com/vilorianavarro-cloud/apagar-pantalla-tv/releases)**).
2. Pásalo a la TV (con un gestor de archivos, Downloader, o `adb install ApagarPantalla.apk`).
3. Abre la app **Apagar Pantalla** y sigue los pasos en pantalla:
   1. **Activar el servicio de accesibilidad** y encender "Apagar Pantalla". En Android 13/14, si el sistema lo bloquea como "ajuste restringido", ve a Ajustes → Apps → Apagar Pantalla → (menú) **Permitir ajustes restringidos**, y vuelve a activarlo.
   2. **Mapear un botón**: pulsa el botón en la app y luego, en el control, el botón que quieras usar (uno que no uses, de color, etc.).
4. Pon tu música en cualquier app y pulsa ese botón: la pantalla se apaga y el sonido sigue. Cualquier tecla la enciende.

Opcional, por ADB, para que el estado quede reflejado en el sistema:
```
adb shell pm grant com.vilo.apagarpantalla android.permission.WRITE_SECURE_SETTINGS
```

## Compilar (desarrolladores)

Ábrelo en **Android Studio** y pulsa Run/Build. No tiene dependencias externas (solo el framework de Android).

Por línea de comandos:
```
./gradlew assembleRelease
```
El APK queda en `app/build/outputs/apk/release/`. Fírmalo con tu propia llave.

## Limitaciones

- Solo televisores con chip **MediaTek** que tengan `com.mediatek.extservice` con el servicio `RenderService`. En otras marcas/chips (por ejemplo Amlogic, Realtek) no funcionará tal cual.
- El número de transacción (58) y la interfaz podrían cambiar con una actualización del sistema de la TV.
- Requiere activar el servicio de accesibilidad (una sola vez).

## Aviso

Software ofrecido "tal cual", sin garantía. Lo usas bajo tu propia responsabilidad en tu propio equipo. No está afiliado a MediaTek, Google, ni a ningún fabricante.

## Licencia

MIT — ver [LICENSE](LICENSE).
