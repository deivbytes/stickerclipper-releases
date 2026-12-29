# StickerClipper

Extensión gratuita para Chrome de escritorio que convierte un momento de un video en un sticker animado con sonido y lo envía desde WhatsApp Web. Todo se hace en tu computadora, sin crear una cuenta.

Este repositorio contiene solo las descargas. La guía y la política de privacidad están en [stickerclipper.deivbytes.fyi](https://stickerclipper.deivbytes.fyi).

**Versión alpha.** Puede tener fallas y cambiar sin aviso.

## Instalar desde el ZIP

1. Abre [Releases](../../releases) y descarga `stickerclipper-<versión>.zip` y su archivo `.sha256`.
2. Comprueba que el SHA-256 coincida. En macOS: `shasum -a 256 stickerclipper-<versión>.zip`. En Windows: `Get-FileHash stickerclipper-<versión>.zip`.
3. Descomprime el ZIP en una carpeta que vayas a conservar.
4. Abre `chrome://extensions`, activa el **modo de desarrollador** y pulsa **Cargar descomprimida** (Load unpacked).
5. Elige la carpeta que contiene `manifest.json`.

La instalación manual no se actualiza sola. Los pasos para actualizar, respaldar tu galería y desinstalar están en la [guía](https://stickerclipper.deivbytes.fyi/guia).

## Antes de usarla

- Usa solo videos tuyos o con permiso de quien los hizo.
- El envío no es una función oficial de WhatsApp. Puede dejar de funcionar, y WhatsApp puede restringir cuentas.
- Desinstalar la extensión borra tu galería. Expórtala antes.

## Licencia

El uso es gratuito, según la [licencia](LICENSE). El paquete incluye software de terceros con sus propias licencias: consulta los [avisos](AVISOS-DE-TERCEROS.md).

StickerClipper no está afiliada, respaldada ni producida por WhatsApp, Instagram, Facebook, Meta ni Google.
