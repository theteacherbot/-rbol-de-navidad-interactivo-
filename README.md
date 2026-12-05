# Árbol de Navidad interactivo

Aplicación web contenida en un único archivo `index.html`, desarrollada con HTML5, CSS3 y JavaScript puro. La interfaz está en español y presenta un árbol navideño interactivo con bolas asociadas a distintos países, fondos personalizados, jingles y tarjetas informativas con efecto glassmorphism.

Incluye además el modo **Deseo secreto**: un pequeño botón permite pedir un deseo y convertirlo en una estrella persistente dentro del árbol.

- **Demo publicada:** <https://theteacherbot.github.io/-rbol-de-navidad-interactivo-/>
- No requiere instalación, dependencias ni proceso de compilación.

## Características

- 24 bolas (países y proyecto) colocadas automáticamente sobre el árbol.
- Fondo, tarjeta informativa y jingle propios para cada bola.
- Efecto de fundido entre fondos y tarjetas con `backdrop-filter`.
- Compatible con ratón y pantallas táctiles.
- Toque breve en móvil: el pergamino aparece al tocar y el jingle suena al levantar el dedo.
- Modo **Deseo secreto** con estrellas persistentes guardadas en el navegador.
- Interfaz accesible: diálogo con foco atrapado, cierre con `Escape` y respeto a `prefers-reduced-motion`.

## Estructura de carpetas

```text
-arbol-de-navidad-interactivo-/
├── index.html      # Toda la aplicación: CSS, HTML y JavaScript
├── README.md
├── LICENSE
├── Bolas/          # Imágenes PNG de las bolas (Arg.png, Col.png, …)
├── Fondos/         # Fondos PNG de cada país (Arg.png, Col.png, …)
└── Jingles/        # Videos MP4 de cada jingle y Jingles/Red.png
```

Los archivos que no estén incluidos en la lista `BOLAS` se ignoran. La bola `Red` representa el proyecto y se usa como escenario inicial.

## Funcionamiento

### Escena inicial

- El fondo inicial es `Fondos/Red.png`.
- La imagen `Jingles/Red.png` se muestra como elemento fijo independiente en la parte superior.
- Las bolas se colocan aleatoriamente sobre el árbol con el mismo diámetro.
- El algoritmo evita superposiciones, la zona de la estrella, los bordes del árbol y la zona reservada inferior derecha.
- El tamaño y la distribución se recalculan al cambiar el tamaño u orientación de la ventana.
- El escenario mantiene una proporción 9:16 en escritorio y ocupa toda la pantalla en móvil vertical.

### Interacción con ratón

- Al pasar el cursor sobre una bola:
  - Se cambia suavemente el fondo al archivo correspondiente de `Fondos/`.
  - Se carga y reproduce el jingle correspondiente de `Jingles/`.
  - Se oculta gradualmente `Jingles/Red.png`.
  - Se muestra el video del jingle en la parte superior.
  - Se resalta la bola activa.
  - Aparece el tooltip **“Pulse para escuchar o detener el jingle”**.
  - Aparece la tarjeta informativa del país.
- Al salir de todas las bolas, el jingle se detiene y la escena vuelve al estado inicial tras un margen de 500 ms.
- El audio nunca se reproduce automáticamente al cargar la página: necesita una interacción del usuario.

### Interacción táctil

- Un toque breve sobre una bola muestra el pergamino de inmediato.
- El jingle se solicita al levantar el dedo (`pointerup`), que es el gesto que los navegadores móviles aceptan para reproducir audio.
- Se usa `click` como respaldo para navegadores que no entregan `pointerup` de forma fiable.
- `pointerleave` se ignora en táctil: se dispara al levantar el dedo y no debe detener el jingle recién activado.
- Un toque en una zona vacía restablece la escena.

## Modo Deseo secreto

### Cómo se usa

1. Pulsa el botón **✦ Deseo** de la esquina superior izquierda.
2. La escena entra en calma: se detiene el jingle, se retira la tarjeta y las luces se atenúan.
3. Cruza una estrella fugaz y aparece el formulario.
4. Escribe un deseo o elige una de las sugerencias rápidas.
5. Pulsa **Colocar mi estrella ✦**. El deseo se guarda y se dibuja como una estrella dentro del árbol.
6. Puedes pulsar **Verlo en el árbol** para cerrar el diálogo y resaltar la nueva estrella.

### Detalles

- Al tocar una estrella aparece una burbuja con el texto del deseo; se oculta sola a los pocos segundos.
- El botón **Deseo** muestra un contador con el número de estrellas.
- Las estrellas se colocan evitando las bolas, los bordes del árbol, la zona del video y otras estrellas.
- Se pueden guardar hasta **24 deseos**.
- **Borrar todos** pide una segunda confirmación antes de eliminar los deseos.
- El diálogo se puede cerrar con la **✕**, con **Ahora no**, con **Cerrar**, pulsando fuera del panel o con `Escape`.
- El texto de los deseos se inserta en la interfaz con `textContent`, nunca como HTML.

### Dónde se guardan los deseos

Los deseos se almacenan en `localStorage` bajo la clave:

```text
arbolNavidadDeseos.v1
```

Cada deseo guarda `texto`, `fecha` y su posición `x`/`y` en porcentaje, de modo que las estrellas no se muevan entre visitas.

> **Importante:** los deseos son locales a cada navegador y dispositivo. No se comparten entre visitantes ni se envían a ningún servidor. Si se borran los datos del sitio o se navega en modo privado, los deseos desaparecen. Para un árbol compartido haría falta un backend o un almacenamiento común.

## Cómo actualizar la lista de bolas

La aplicación no puede listar automáticamente el contenido de una carpeta desde el navegador. Por eso, la lista se encuentra al comienzo del JavaScript de `index.html`, en la constante `BOLAS`:

```js
const BOLAS = [
  "Red", "Col", "Ven", "Arg", "Bol", "Chi", "Cub", "Ecu", "Esp", "Gua",
  "Hon", "Mex", "PAN", "Par", "PRi", "RDo", "Sal", "Uru", "Usa", "Vie",
  "Bra", "Nic", "Per", "Cos"
];
```

Para añadir una bola nueva, por ejemplo `Chile2`, deben existir estos archivos:

```text
Bolas/Chile2.png
Fondos/Chile2.png
Jingles/Chile2.mp4
```

Después se añade el nombre a `BOLAS`:

```js
const BOLAS = ["Red", "Col", "Chile2"];
```

El nombre debe coincidir exactamente con los nombres de archivo, incluyendo mayúsculas y minúsculas.

## Información de los países

La información de las tarjetas se configura en el objeto `PAISES`, dentro de `index.html`:

```js
const PAISES = {
  Col: {
    nombre: "Colombia",
    frase: "La Navidad empieza con el Día de las Velitas.",
    detalle: "Día de las Velitas"
  }
};
```

Si una bola está incluida en `BOLAS` pero no tiene una entrada en `PAISES`, la tarjeta mostrará únicamente el nombre de la bola.

## Constantes de configuración visual

Las principales zonas configurables están al comienzo del JavaScript de `index.html`. Sus coordenadas son porcentajes del escenario o de la imagen de fondo, según se indica.

### Zona del árbol

`ZONA_ARBOL` define el polígono donde se pueden colocar las bolas. Sus coordenadas son porcentajes de la imagen del fondo:

```js
const ZONA_ARBOL = [
  { x: 17.5, y: 13.5 },
  { x: 31, y: 31 },
  { x: 47, y: 55 },
  { x: 53, y: 79 },
  { x: -2, y: 79 },
  { x: 0, y: 55 },
  { x: 8, y: 32 }
];
```

### Zona de la estrella

`ESTRELLA` indica el centro y el radio de exclusión de la estrella de la punta:

```js
const ESTRELLA = { x: 18, y: 8.2, radio: 7.5 };
```

### Video del jingle

`ZONA_VIDEO` controla la posición y el ancho del video que aparece al seleccionar una bola:

```js
const ZONA_VIDEO = {
  x: 30,
  y: 5,
  ancho: 40
};
```

### Tarjeta glassmorphism

`ZONA_TARJETA` controla su posición, ancho y altura máxima:

```js
const ZONA_TARJETA = {
  x: 4,
  inferior: 2.5,
  ancho: 92,
  altoMax: 17.5
};
```

La tarjeta conserva las variables, transparencias, desenfoque, bordes, sombras y alternativa de compatibilidad definidos en `.glass`.

### Zona reservada inferior

`ZONA_REPRODUCTOR` es un nombre histórico: la aplicación ya no muestra controles Play/Pause, pero la constante se conserva como zona reservada para que las bolas no ocupen esa esquina:

```js
const ZONA_REPRODUCTOR = {
  x: 58.5,
  y: 85,
  ancho: 37.5,
  alto: 12
};
```

### Colocación de bolas

`COLOCACION` agrupa los parámetros del algoritmo:

```js
const COLOCACION = {
  margenEntreBolas: 0.06,
  margenBordeZona: 0.012,
  margenBordeEscenario: 0.012,
  diametroMaxPctAlto: 9,
  diametroMinPctAlto: 2.4,
  pasoPctAlto: 0.35,
  reintentosPorTamano: 5,
  candidatosPorBola: 160
};
```

## Personalizar el modo Deseo secreto

Al comienzo del bloque del modo deseo se encuentran estas constantes:

```js
const CLAVE_DESEOS = "arbolNavidadDeseos.v1";
const MAX_DESEOS = 24;
const SUGERENCIAS_DESEOS = [
  "Salud para mi familia",
  "Un año con más risas",
  "Aprender algo nuevo",
  "Paz para el mundo",
  "Viajar y conocer",
  "Reencontrarme con los míos"
];
```

- `CLAVE_DESEOS`: clave de `localStorage`. Cámbiala si quieres empezar de cero sin borrar datos.
- `MAX_DESEOS`: número máximo de estrellas.
- `SUGERENCIAS_DESEOS`: textos de los botones de sugerencia.

Los estilos del botón, las estrellas, la burbuja, el panel y la estrella fugaz están agrupados bajo el comentario **MODO DESEO SECRETO** en el CSS.

## Cómo probar la aplicación

Algunos navegadores restringen la carga de imágenes y videos cuando se abre un HTML directamente mediante `file://`. Se recomienda iniciar un servidor local.

### Con Python

Abre una terminal dentro de la carpeta del proyecto y ejecuta:

```bash
python -m http.server 8000
```

Después abre en el navegador:

```text
http://localhost:8000/
```

También puede utilizarse otro puerto:

```bash
python -m http.server 8123
```

En ese caso, la dirección será:

```text
http://localhost:8123/
```

## Publicación en GitHub Pages

El proyecto se publica desde la rama `main`:

1. Haz commit y push de los cambios a `main`.
2. GitHub Pages reconstruye el sitio automáticamente.
3. La URL publicada es <https://theteacherbot.github.io/-rbol-de-navidad-interactivo-/>.

GitHub Pages puede mantener el HTML en caché hasta 10 minutos (`Cache-Control: max-age=600`). Si no ves los cambios, recarga con `Ctrl+F5` o abre la URL con un parámetro nuevo, por ejemplo `?v=2`.

## Compatibilidad

- Navegadores modernos con soporte para HTML5, CSS3, video MP4 y Pointer Events.
- Compatible con ratón y pantallas táctiles.
- Usa `localStorage` para los deseos; si el navegador lo bloquea, los deseos solo duran la visita actual.
- El escenario utiliza `touch-action: none` para evitar desplazamientos y zooms accidentales durante la interacción.
- `backdrop-filter` tiene alternativa visual para navegadores que no lo admiten.

## Solución de problemas

### No aparece un fondo

Comprueba que el archivo exista en `Fondos/` y que su nombre coincida exactamente con el valor de `BOLAS`.

### No aparece un jingle

Comprueba que exista el archivo correspondiente en `Jingles/` y que sea un video `.mp4` válido. Si falta, la aplicación utiliza `Jingles/Red.mp4` como alternativa.

### El navegador no reproduce el audio

El audio solo se inicia tras una interacción del usuario. En móvil, toca una bola y levanta el dedo; si el navegador bloquea el primer intento, vuelve a tocar la bola.

### Las bolas no coinciden con el árbol

Ajusta `ZONA_ARBOL` y vuelve a cargar la página.

### Una bola queda demasiado cerca de la estrella

Aumenta el valor `radio` de `ESTRELLA`.

### El video o la zona reservada están mal ubicados

Ajusta `ZONA_VIDEO` o `ZONA_REPRODUCTOR`, según corresponda.

### La tarjeta está mal ubicada

Ajusta `ZONA_TARJETA`.

### Los deseos no aparecen o no se guardan

- Comprueba que el navegador permite `localStorage` (no está en modo privado ni con el almacenamiento del sitio bloqueado).
- Revisa la clave `arbolNavidadDeseos.v1` en las herramientas de desarrollo.
- Si el árbol ya tiene 24 estrellas, borra algún deseo antes de añadir otro.

### Una estrella de deseo tapa una bola

Las estrellas se colocan evitando las bolas existentes. Si cambias mucho `ZONA_ARBOL` o el tamaño del escenario, borra y vuelve a crear los deseos para recalcular sus posiciones.

### Los cambios publicados no aparecen

GitHub Pages cachea el HTML hasta 10 minutos. Fuerza la recarga o usa una URL con un parámetro nuevo.

## Tecnologías utilizadas

- HTML5
- CSS3 (variables, animaciones, `backdrop-filter`)
- JavaScript vanilla
- Pointer Events
- Video y audio HTML5
- `localStorage` para la persistencia de los deseos
- SVG en línea para las estrellas

## Licencia

Consulta el archivo [LICENSE](LICENSE) del repositorio.
