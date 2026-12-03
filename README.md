# Árbol de Navidad interactivo

Aplicación web en un único archivo `index.html`, desarrollada con HTML5, CSS y JavaScript puro. La interfaz está en español y presenta un árbol navideño interactivo con bolas asociadas a distintos países, fondos personalizados, jingles y tarjetas informativas con efecto glassmorphism.

## Estructura de carpetas

```text
red/
├── index.html
├── README.md
├── Bolas/
│   ├── Arg.png
│   ├── Col.png
│   ├── Mex.png
│   └── ...
├── Fondos/
│   ├── Arg.png
│   ├── Col.png
│   ├── Mex.png
│   └── ...
├── Jingles/
│   ├── Arg.mp4
│   ├── Col.mp4
│   ├── Red.mp4
│   ├── Red.png
│   └── ...
└── Tarjetas/
```

## Funcionamiento

- El fondo inicial es `Fondos/Red.png`.
- La imagen `Jingles/Red.png` se muestra como elemento fijo independiente en la parte superior.
- Las bolas se colocan aleatoriamente sobre el árbol.
- Todas las bolas tienen el mismo diámetro.
- El algoritmo evita superposiciones, la zona de la estrella y la zona del reproductor.
- El tamaño y la distribución se recalculan al cambiar el tamaño u orientación de la ventana.
- Al pasar el cursor o el dedo sobre una bola:
  - Se cambia suavemente el fondo al archivo correspondiente de `Fondos/`.
  - Se carga el jingle correspondiente de `Jingles/`.
  - Se oculta gradualmente `Jingles/Red.png`.
  - Se muestra el video del jingle en la parte superior.
  - Se resalta la bola activa.
  - Aparece un tooltip con el mensaje: **“Pulse para escuchar o detener el jingle”**.
  - Aparece la tarjeta informativa glassmorphism del país.
- Al hacer clic o tocar una bola se reproduce el jingle. Otro clic lo detiene.
- Al salir de todas las bolas, la aplicación vuelve al escenario inicial y detiene el jingle.
- El audio nunca se reproduce automáticamente al cargar la página.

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

Las principales zonas configurables están al comienzo del JavaScript de `index.html`.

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

`ESTRELLA` indica el centro y el radio de exclusión de la estrella:

```js
const ESTRELLA = { x: 18, y: 8.2, radio: 7.5 };
```

### Caja de controles

`ZONA_REPRODUCTOR` controla la posición y dimensiones de la caja de los botones Play/Pause. Sus valores son porcentajes del escenario 9:16:

```js
const ZONA_REPRODUCTOR = {
  x: 58.5,
  y: 89,
  ancho: 37.5,
  alto: 15
};
```

Además, la caja tiene un desplazamiento visual adicional de `-100px` mediante CSS para separarla de la tarjeta glassmorphism.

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

## Cómo probar la aplicación

Algunos navegadores restringen la carga de imágenes y videos cuando se abre un HTML directamente mediante `file://`. Se recomienda iniciar un servidor local.

### Con Python

Abre una terminal dentro de la carpeta `red` y ejecuta:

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

## Compatibilidad

- Navegadores modernos con soporte para HTML5, CSS3, video MP4 y Pointer Events.
- Compatible con ratón y pantallas táctiles.
- En dispositivos táctiles se utiliza `document.elementFromPoint()` durante `pointermove`.
- El escenario utiliza `touch-action: none` para evitar desplazamientos y zooms accidentales durante la interacción.

## Solución de problemas

### No aparece un fondo

Comprueba que el archivo exista en `Fondos/` y que su nombre coincida exactamente con el valor de `BOLAS`.

### No aparece un jingle

Comprueba que exista el archivo correspondiente en `Jingles/` y que sea un video `.mp4` válido. Si falta, la aplicación utiliza `Jingles/Red.mp4` como alternativa.

### Las bolas no coinciden con el árbol

Ajusta `ZONA_ARBOL` y vuelve a cargar la página.

### Una bola queda demasiado cerca de la estrella

Aumenta el valor `radio` de `ESTRELLA`.

### El video o los controles están mal ubicados

Ajusta `ZONA_VIDEO` o `ZONA_REPRODUCTOR`, según corresponda.

### La tarjeta está mal ubicada

Ajusta `ZONA_TARJETA`.

## Tecnologías utilizadas

- HTML5
- CSS3
- JavaScript vanilla
- Pointer Events
- Video HTML5
- CSS `backdrop-filter` con alternativa para navegadores incompatibles
