# snowman-glyph

Animación generativa de un muñeco de nieve en glifos 3D sobre `<canvas>` (`snowman.ts`), con nevada inicial, tres esferas volumétricas, bufanda carmesí, brazos de rama, ojos y botones de carbón, nariz de zanahoria, sombrero de copa, aurora boreal en el fondo, visor de código sincronizado y modal de dedicatoria por enlace.

## Controles

- `pausar` / `Espacio`: pausar o reanudar la animación (ciclo de 15 s)
- `00s` / `R`: reiniciar desde la nevada inicial
- `ocultar código` / `C`: mostrar u ocultar el panel sincronizado de `snowman.ts`
- `dedicar`: generar un enlace personalizado (`?para=...&msg=...&de=...&code=0`)

## Deploy en Vercel

Sitio 100% estático (sin paso de build, sirve `index.html` directamente):

- Importar en Vercel: `https://vercel.com/new/import?s=https://github.com/anthony-huice/snowman-glyph`
