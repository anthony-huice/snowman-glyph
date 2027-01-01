# Trust me — Dancing Ditto (`matias.ma/nsfw/` clone)

Clon editable estilo `matias.ma/nsfw/` en un solo archivo estático (`index.html`): pantalla inicial con el botón **Trust me** que desbloquea el audio en móvil y escritorio, seguida de un Dancing Ditto animado a 60 fps sobre fondo arcoíris con rayos disco, mini-Dittos en conga, confeti, gorrito de fiesta y banner flotante (`Feliz año nuevo tú 🐧👍`).

## Cómo editarlo (`CONFIG` en `index.html`)

Al inicio del `<script>` en `index.html` encontrarás el objeto `CONFIG` para personalizar todo rápido:

- `gateButtonText`: texto del botón inicial (`'Trust me'`)
- `greetingText`: mensaje superior (`'Feliz año nuevo tú 🐧👍'`, también editable por URL con `?msg=...`)
- `audioSrc`: ruta al audio real (`'./song.mp3'`). Si colocas un archivo `song.mp3` en la raíz del repo, se reproduce automáticamente en bucle; mientras no exista, suena una pista Conga sintetizada con Web Audio API.
- `videoSrc`: ruta opcional a un `.mp4` (ej. `'./video.mp4'`) si prefieres usar video con audio.
- `bpm`: velocidad del baile (`128`)
- `partyHat`: mostrar u ocultar el gorrito de fiesta (`true` / `false`)

## Controles

- Clic / toque en la pantalla: Ditto salta, gira y lanza una explosión de confeti
- Botón `🔊` / `🔇` o tecla `M`: silenciar o reactivar el audio
- Botón `?`: información rápida

## Deploy en Vercel

Sitio 100% estático (sin paso de build, sirve `index.html` y `song.mp3` directamente):

- Producción: https://snowman-glyph.vercel.app

