# learn-audio

Audios de frases (mp3) para la version web de la app Learn, publicados con GitHub Pages.

Estructura (la URL principal se configura en la app, `assets/config/audio_web.json`):

```
audio/<idioma>/manifest.json            {"v":1,"lang":"es","rate":0.6,"items":{"<checksum del texto>":"<tema>/<clave>.mp3"}}
audio/<idioma>/<tema>/<clave>.mp3
```

Se generan con `tool/phrase_audio/publish.dart` (repositorio FrontEndF, carpeta `sapp_learn`).
Repositorio de PRUEBA: el contenido, la licencia del audio y el alojamiento definitivo aun estan por decidir.
