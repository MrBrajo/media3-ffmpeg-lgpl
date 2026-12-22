# media3-ffmpeg-decoder (build LGPL)

Receta de compilación del módulo **`decoder_ffmpeg` de AndroidX Media3** con
**FFmpeg en modo LGPL**, para usarlo en aplicaciones de código cerrado.

Este repositorio **no contiene** el código de ninguna aplicación: solo el
workflow que compila la librería desde sus fuentes públicas.

## Qué produce

Un `.aar` con el `FfmpegAudioRenderer` de Media3 y los siguientes
decodificadores de audio:

```
flac  alac  pcm_mulaw  pcm_alaw  mp3  aac  ac3  eac3  dca  mlp  truehd
```

Es decir: **Dolby Digital (AC3), Dolby Digital Plus (E-AC3), DTS y TrueHD**
por software, además de los formatos comunes.

## Por qué existe

Google **no publica** este módulo en su repositorio Maven, así que cada quien
debe compilarlo. El prebuilt más conocido
(`org.jellyfin.media3:media3-ffmpeg-decoder`) se distribuye bajo **GPL-3.0**,
lo que obligaría a liberar el código fuente **completo** de cualquier app que
lo incluya.

Sin embargo, las piezas de base no son GPL:

| Componente | Licencia |
|---|---|
| `decoder_ffmpeg` (androidx/media) | Apache-2.0 |
| FFmpeg compilado sin `--enable-gpl` | LGPL-2.1-or-later |

Compilándolo acá se obtiene **la misma funcionalidad**, pero bajo LGPL +
Apache, que sí permiten su uso en una app propietaria.

Lo que convierte a FFmpeg en GPL son componentes como **x264, x265, xvid,
vid.stab o libpostproc** — todos codificadores de video, que este build no
incluye porque solo decodifica audio. El workflow además **verifica** que no se
hayan activado (`CONFIG_GPL` / `CONFIG_NONFREE`) y falla si ocurre.

## Cómo usarlo

1. Creá un repositorio **público** en GitHub y subí el contenido de esta
   carpeta (debe quedar `.github/workflows/build-ffmpeg-decoder.yml` en la raíz).
2. Entrá a la pestaña **Actions** → *Build FFmpeg audio decoder (LGPL) for
   Media3* → **Run workflow**.
3. Revisá los parámetros:
   - `media3_version`: debe coincidir con la versión de Media3 de la app.
   - `ffmpeg_branch`: `release/6.0` (la recomendada por la documentación oficial).
   - `android_abi`: debe ser menor o igual al `minSdk` de la app.
4. Cuando termine (~30-60 min la primera vez), descargá el artefacto
   **`media3-ffmpeg-decoder-lgpl`**. Trae el `.aar` y un `BUILD-INFO.txt`.

## Cómo integrarlo en la app

1. Copiá el `.aar` a `app/libs/` del proyecto.
2. En `app/build.gradle`, reemplazá la dependencia de Jellyfin:

```diff
- implementation 'org.jellyfin.media3:media3-ffmpeg-decoder:1.9.0+1'
+ implementation files('libs/media3-ffmpeg-decoder-release.aar')
```

   (ajustá el nombre del archivo al que realmente descargues)

3. Recompilá y verificá que el audio AC3/DTS siga funcionando. **No hace falta
   tocar ninguna otra línea de código**: el renderer y su API son los mismos.

## Cumplimiento de la LGPL

Usar FFmpeg bajo LGPL en una app cerrada es válido, pero exige estas cuatro
cosas. Ninguna implica publicar el código de la aplicación.

1. **Enlace dinámico.** El `.aar` incluye las librerías como `.so`, que se
   cargan dinámicamente. Se cumple solo.
2. **Acceso al código fuente de FFmpeg** (no al de la app). Alcanza con
   publicar este repositorio y enlazarlo desde la app.
3. **Aviso de licencia dentro de la app**, normalmente en una pantalla de
   "Licencias de código abierto". Texto sugerido:

   > Esta aplicación utiliza FFmpeg (https://ffmpeg.org), licenciado bajo
   > LGPL-2.1-or-later, compilado sin componentes GPL ni non-free. El código
   > fuente y la receta de compilación están disponibles en: `<URL del repo>`.
   > También incluye AndroidX Media3, licenciado bajo Apache-2.0.

4. **Posibilidad de reemplazar la librería.** No ofuscar ni impedir sustituir
   los `.so`. El comportamiento por defecto ya lo permite.

Guardá el `BUILD-INFO.txt` de cada compilación: documenta los commits exactos y
las opciones usadas, que es lo que respalda el punto 2.

> Esto es información general, no asesoramiento legal. Para distribución
> comercial conviene que lo revise un profesional.
