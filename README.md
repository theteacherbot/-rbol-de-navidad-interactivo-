# Árbol de Navidad interactivo

Aplicación web contenida en un único archivo `index.html`, desarrollada con HTML5, CSS3 y JavaScript puro. La interfaz está en español y presenta un árbol navideño interactivo con bolas dedicadas a familiares y amigos, fondos personalizados, jingles y tarjetas informativas con efecto glassmorphism.

Incluye además el modo **Deseo secreto**: un pequeño botón permite pedir un deseo y convertirlo en una estrella persistente dentro del árbol.

- **Demo publicada:** <https://theteacherbot.github.io/-rbol-de-navidad-interactivo-/>
- No requiere instalación, dependencias ni proceso de compilación.

## Características

- 16 bolas (familia y amigos) colocadas automáticamente sobre el árbol.
- Fondo, jingle y tarjeta informativa propios para cada bola, con respaldos si falta algún archivo.
- Efecto de fundido entre fondos y tarjetas con `backdrop-filter`.
- Compatible con ratón y pantallas táctiles.
- Toque breve en móvil: el pergamino aparece al tocar y el jingle suena al levantar el dedo.
- Modo **Deseo secreto** con estrellas persistentes guardadas en el navegador.
- Interfaz accesible: bolas navegables con `Tab` y activables con `Enter`/`Espacio`, diálogo con foco atrapado, cierre con `Escape` y respeto a `prefers-reduced-motion`.
- Imágenes de bolas optimizadas (512 × 512 px, ~1,4 MB en total).

## Estructura de carpetas

```text
-arbol-de-navidad-interactivo-/
├── index.html      # Toda la aplicación: CSS, HTML y JavaScript
├── README.md
├── LICENSE
├── Bolas/          # Imágenes PNG de las bolas (Fam.png, Ali.png, …)
│   └── _originales/  # Copias de seguridad; no se usan en la aplicación
├── Fondos/         # Fondos PNG (Red.png, arbol.png, San Vicente.png, …)
└── Jingles/        # Videos MP4 de cada jingle y Jingles/Red.png
```

Los archivos que no estén incluidos en la lista `BOLAS` se ignoran. La bola `Red` representa a la familia y se usa como escenario inicial.

## Funcionamiento

### Escena inicial

- El fondo inicial es `Fondos/Red.png`.
- La imagen `Jingles/Red.png` se muestra como elemento fijo independiente en el extremo derecho.
- Las bolas se colocan aleatoriamente sobre el árbol con el mismo diámetro.
- El algoritmo evita superposiciones, la zona de la estrella, los bordes del árbol y la zona reservada inferior derecha.
- El tamaño y la distribución se recalculan al cambiar el tamaño u orientación de la ventana.
- El escenario mantiene una proporción 9:16 en escritorio y ocupa toda la pantalla en móvil vertical.

### Interacción con ratón

- Al pasar el cursor sobre una bola:
  - Se cambia suavemente el fondo al archivo correspondiente de `Fondos/`.
  - Se carga y reproduce el jingle correspondiente de `Jingles/`.
  - Se oculta gradualmente `Jingles/Red.png`.
  - Se muestra el video del jingle en el extremo derecho, en la misma caja que el pergamino estático.
  - Se resalta la bola activa.
  - Aparece el tooltip **“Elige esta bola para escuchar el jingle”**.
  - Aparece la tarjeta informativa de la bola.
- Al salir de todas las bolas, el jingle se detiene y la escena vuelve al estado inicial tras un margen de 500 ms.
- El audio nunca se reproduce automáticamente al cargar la página: necesita una interacción del usuario.

### Interacción táctil

- Un toque breve sobre una bola muestra el pergamino de inmediato.
- El jingle se solicita al levantar el dedo (`pointerup`), que es el gesto que los navegadores móviles aceptan para reproducir audio.
- Se usa `click` como respaldo para navegadores que no entregan `pointerup` de forma fiable.
- `pointerleave` se ignora en táctil: se dispara al levantar el dedo y no debe detener el jingle recién activado.
- Un toque en una zona vacía restablece la escena.

## Bolas, fondos y tarjetas

### Lista de bolas (`BOLAS`)

La aplicación no puede listar automáticamente el contenido de una carpeta desde el navegador. Por eso, la lista se encuentra al comienzo del JavaScript de `index.html`, en la constante `BOLAS`:

```js
const BOLAS = [
  "Fam", "Ali", "Ant", "Car", "Cis", "Cla",
  "Dan", "Edg", "Eli", "Fel", "Ger", "Lil", "Mar", "Red", "Ros", "Tom"
];
```

Para añadir una bola nueva, por ejemplo `Nueva`, deben existir estos archivos:

```text
Bolas/Nueva.png
Fondos/Nueva.png
Jingles/Nueva.mp4
```

Después se añade el nombre a `BOLAS`:

```js
const BOLAS = ["Red", "Fam", "Nueva"];
```

El nombre debe coincidir exactamente con los nombres de archivo, incluyendo mayúsculas y minúsculas.

### Fondos con nombre distinto (`FONDOS_POR_BOLA`)

Algunas bolas usan un fondo cuyo archivo no coincide con su nombre:

```js
const FONDOS_POR_BOLA = {
  Fam: "arbol",
  Cis: "San Vicente",
  Ros: RUTAS.fondoInicial
};
```

El resto usa `Fondos/<nombre de la bola>.png`. Si añades `Fondos/Fam.png`, `Fondos/Cis.png` o `Fondos/Ros.png`, elimina su entrada de este objeto.

### Bolas sin imagen (`BOLAS_SIN_IMAGEN`)

La bola `Red` no usa `Bolas/Red.png`: se dibuja con el círculo de respaldo del CSS (`.bola.sin-imagen`). Está declarada en `BOLAS_SIN_IMAGEN`:

```js
const BOLAS_SIN_IMAGEN = new Set(["Red"]);
```

Si añades `Bolas/Red.png`, quita `"Red"` de ese set. Lo mismo ocurre con el icono de su tarjeta.

### Textos de las tarjetas (`PAISES`)

La información de las tarjetas se configura en el objeto `PAISES` (el nombre es histórico), dentro de `index.html`:

```js
const PAISES = {
  Fam: {
    nombre: "Familia",
    frase: "Una esfera navideña que reúne a toda la Familia.",
    detalle: "Esfera de la familia"
  }
};
```

Si una bola está incluida en `BOLAS` pero no tiene una entrada en `PAISES`, la tarjeta mostrará únicamente el nombre de la bola.

El icono de la tarjeta usa el mismo PNG que la bola. Si la imagen no existe, se oculta y se muestra el círculo de respaldo.

## Imágenes de las bolas

Las 15 imágenes de `Bolas/` están preparadas para la web:

- **512 × 512 px** y paleta de **256 colores**, lo que reduce el conjunto de ~18 MB a ~1,4 MB.
- Las bolas `Fam`, `Ali`, `Car`, `Cis`, `Dan`, `Edg`, `Eli`, `Lil`, `Mar`, `Ros` y `Tom` tienen el fondo blanco recortado con canal alfa, para que se integren en el árbol sin marco.
- Las bolas `Ant`, `Cla`, `Ger` y `Fel` ya tenían un fondo oscuro que ocupa todo el círculo, por lo que no necesitan transparencia.

### Caché (`VERSION_BOLAS`)

Las imágenes se solicitan con un parámetro de versión:

```js
const VERSION_BOLAS = "2026-12-07b";
```

Al reemplazar o retocar un PNG de `Bolas/`, sube `VERSION_BOLAS` (por ejemplo a `"2026-12-08"`) para que los navegadores descarguen la versión nueva al recargar.

### Copias de seguridad

`Bolas/_originales/` guarda los archivos originales antes de recortar el fondo y de optimizarlos. Esa carpeta no se usa en la aplicación. Ten en cuenta que las 11 bolas recortadas allí conservan el fondo blanco original: si las restauras, volverá el marco.

Si prefieres no publicar esas copias en GitHub, añade `Bolas/_originales/` a tu `.gitignore`; la aplicación funciona igual sin esa carpeta.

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

El video ocupa exactamente la misma caja que el pergamino estático `Jingles/Red.png`: misma separación superior y derecha y el mismo ancho, `min(250px, 50 % del escenario)`. Así, al pasar del pergamino estático al video, el contenido no cambia de tamaño ni de posición. Se controla desde el CSS de `#videoJingle`, igual que `#staticJingleRed`:

```css
#videoJingle {
  top: var(--rg-top, 10px);
  right: max(calc(var(--u, 5px) * 4), env(safe-area-inset-right, 0px));
  width: min(250px, calc(var(--u, 5px) * 50));
  aspect-ratio: 9 / 16;
}
```

La zona que evitan las estrellas de deseos se mide con `getBoundingClientRect()` del propio video, no con una constante aparte.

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

Las imágenes de `Bolas/` llevan su propio `?v=` (`VERSION_BOLAS`), así que al reemplazarlas solo hace falta subir esa constante; no dependen de la caché del HTML.

## Compatibilidad

- Navegadores modernos con soporte para HTML5, CSS3, video MP4 y Pointer Events.
- Compatible con ratón y pantallas táctiles.
- Usa `localStorage` para los deseos; si el navegador lo bloquea, los deseos solo duran la visita actual.
- El escenario utiliza `touch-action: none` para evitar desplazamientos y zooms accidentales durante la interacción.
- `backdrop-filter` tiene alternativa visual para navegadores que no lo admiten.

## Solución de problemas

### No aparece un fondo

Comprueba que el archivo exista en `Fondos/` y que su nombre coincida exactamente con el valor de `BOLAS` o con la entrada de `FONDOS_POR_BOLA`. Las bolas `Fam`, `Cis` y `Ros` usan fondos propios: `Fam → arbol`, `Cis → San Vicente` y `Ros → Red`. Si añades `Fondos/Fam.png`, `Fondos/Cis.png` o `Fondos/Ros.png`, elimina su entrada de ese objeto.

### No aparece un jingle

Comprueba que exista el archivo correspondiente en `Jingles/` y que sea un video `.mp4` válido. Si falta, la aplicación utiliza `Jingles/Red.mp4` como alternativa.

### El navegador no reproduce el audio

El audio solo se inicia tras una interacción del usuario. En móvil, toca una bola y levanta el dedo; si el navegador bloquea el primer intento, vuelve a tocar la bola.

### Una bola muestra un marco blanco

El PNG tiene un fondo blanco opaco. Usa una imagen con transparencia o recórtale el fondo; después sube `VERSION_BOLAS` para que el navegador no siga mostrando la copia anterior en caché.

### Las bolas no coinciden con el árbol

Ajusta `ZONA_ARBOL` y vuelve a cargar la página.

### Una bola queda demasiado cerca de la estrella

Aumenta el valor `radio` de `ESTRELLA`.

### El video o la zona reservada están mal ubicados

Ajusta los estilos de `#videoJingle` y `#staticJingleRed`, o `ZONA_REPRODUCTOR`, según corresponda.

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

Para las imágenes de `Bolas/`, sube `VERSION_BOLAS` (por ejemplo a `"2026-12-08"`) y recarga.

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
