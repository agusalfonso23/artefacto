# artefacto

**Forja de Artefactos** — herramienta web interactiva y autónoma para forjar cartas
de artefactos con estética tech/neón.

Configurás nombre, clase, rareza, estadísticas y nivel, y la carta se renderiza en
vivo sobre `<canvas>`. El emblema central se genera de forma **determinista a partir
del nombre** (mismo nombre → mismo emblema). Podés forjar uno al azar, girar el
emblema arrastrando, descargar la carta como PNG y copiar los datos en JSON.

## Uso

Abrí `index.html` en cualquier navegador. No requiere servidor ni dependencias
externas — todo es HTML, CSS y Canvas 2D en un único archivo.

## Características

- Clases: Reliquia, Núcleo, Grimorio, Cristal, Autómata, Vórtice.
- Rarezas: Común → Raro → Épico → Legendario → Mítico (cada una con su color y glow).
- Emblema procedural (sigilo geométrico) derivado del nombre.
- Descarga a PNG y copia de datos en JSON al portapapeles.
- Respeta `prefers-reduced-motion`.
