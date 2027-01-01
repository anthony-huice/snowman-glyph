# Trust me (`matias.me/nsfw/` — copia exacta 1 a 1)

Copia exacta 1 a 1 de `matias.me/nsfw/`, desminificada y organizada en un solo archivo estático (`index.html`) para que puedas editar cualquier detalle fácilmente:

- Fondo negro `#000` con el botón morado exacto **`Trust me`** (`#ad68d9` → `#a960d7`) y título `?` → `Conga!`
- Animación `Cue-In` 3D (`2s ease-in-out`, `scale(0.1) rotateX(45deg)` → `scale(1) rotateX(0)`)
- `<canvas>` pixelado a escala `0.5x` (`image-rendering: pixelated` + `imageSmoothingEnabled = false`)
- Borde exterior y contenedor interior redondeado (`32px`, radio `12px`) cambiando de color aleatorio cada `0.4s`
- Spritesheet pixel-art original de 4 frames (`33×29`, `0.085s/frame`) con Ditto gigante centrado y Dittos semitransparentes cruzando la pantalla

## Cómo editarlo (`CONFIG` en `index.html`)

Todo está agrupado en el objeto `CONFIG` al inicio del `<script>` en `index.html`:

- `buttonText` / `preparingText` / `playingTitle`: textos del botón, carga y pestaña
- `audioSrc`: ruta del audio (`"./song.mp3"`). Coloca tu `song.mp3` en la raíz del repositorio para reproducir tu canción real en bucle; mientras no exista, reproduce un respaldo sintetizado para que el botón siempre funcione
- `spriteSrc`, `frameWidth`, `frameHeight`, `frameCount`: spritesheet del personaje
- `animationFrameDuration`, `colorChangeInterval`, `borderInset`, `borderRadius`, `protagonistMaxSize`, `spawnScaleMin/Max`, `spawnSpeedMin/Max`: parámetros exactos de la animación

## Deploy en Vercel

Sitio 100% estático (sin paso de build):

- Producción: https://hola-que-hay.vercel.app (también accesible en https://snowman-glyph.vercel.app)
