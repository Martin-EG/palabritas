# Palabritas con Pío

Juego en español para que los niños pequeños aprendan sus primeras palabras. Recorren un mapa de caricatura, escuchan cada palabra, intentan decirla en voz alta y después encuentran el dibujo correcto.

Es una sola página web (`index.html`), sin dependencias ni instalación. Todo funciona en el navegador y no se envía ningún dato a ningún servidor.

## Cómo se juega

1. **Mapa:** un camino con mundos que se van abriendo. Cada mundo da hasta 3 estrellas.
2. **Aprender:** Pío y Coco presentan una palabra con un dibujo y sus sílabas ("ma-má"). La voz dice la palabra despacio y pregunta "¿Puedes decir mamá?".
3. **Tu turno:** el juego escucha con el micrófono. Si no oye nada, un adulto toca **¡Lo dijo!**.
4. **Jugar:** "¿Dónde está el perro?" con dos opciones grandes. Al acertar hay festejo y la palabra se repite despacio.

## Mundos

Mis primeras palabras, La granja, La comida, Mi casa, Mi cuerpo, ¡A pasear!, El cielo y el jardín, Animales salvajes y Colores. En total son más de 50 palabras con ilustraciones dibujadas en SVG.

## Opciones para adultos

El botón de ajustes (arriba a la derecha) permite:

- Elegir la voz en español y su velocidad.
- Activar o desactivar la escucha con micrófono.
- **Pantalla sencilla:** solo el dibujo y el botón ¡Lo dijo!, sin palabra escrita.
- Poner **fotos o videos propios** a cualquier palabra, por ejemplo mamá o papá saludando.
- Abrir todos los mundos o empezar de cero.

Las fotos, los videos y el progreso se guardan solo en el navegador del dispositivo (IndexedDB y localStorage). No salen del dispositivo.

## Requisitos

- Un navegador moderno. Funciona mejor en Chrome o Safari.
- La voz son audios grabados en la carpeta `audio/` (voz Paulina, español de México), que suenan también en iPhone. Si falta un audio, usa la voz en español del dispositivo (`speechSynthesis`).
- Para que el juego escuche al niño, el navegador debe permitir el micrófono. El reconocimiento de voz de Chrome necesita internet, y en Safari hace falta tener Siri activado. Sin micrófono el juego sigue funcionando con el botón ¡Lo dijo!.

## Ejecutarlo en local

Abre `index.html` en el navegador. Para probar el micrófono es mejor servirlo por `localhost`:

```bash
python3 -m http.server 8000
```

y abre <http://localhost:8000>.

## Estructura

Todo el código está en `index.html`: estilos, ilustraciones SVG, mapa, lógica del juego y reconocimiento de voz. La carpeta `audio/` tiene un archivo `.m4a` por cada frase; su nombre es un hash del texto, así que si cambias una palabra o una frase hay que volver a generar sus audios.
