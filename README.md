# Generador de Plantillas de Tuberías — Boca de Pez

> **Corta el tubo ramal una sola vez, y que asiente perfecto.**
> Genera en segundos la plantilla (boca de pez) para unir dos tubos del mismo o diferente diámetro, en cualquier ángulo — y imprímela a escala real 1:1, lista para recortar y marcar.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=three.js&logoColor=white)
![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green)

---

## ¿Para qué sirve?

Cuando dos tubos se unen — una derivación en T, una bajante que entra a un colector, una estructura, un escape, una baranda — el extremo del tubo que llega (el **ramal**) no se corta recto: hay que recortarlo con una curva que copie la superficie redonda del tubo al que se une (el **principal**). Esa curva es la **boca de pez** (*saddle* en inglés).

Trazarla a mano con compás, papel y prueba y error lleva tiempo y desperdicia tubo. Esta página hace ese trabajo por ti:

1. Le das los dos diámetros y el ángulo.
2. Calcula la curva de intersección real entre los dos cilindros, punto por punto.
3. Te muestra la plantilla desplegada en plano, una simulación 3D de la unión y todas las medidas.
4. La imprimes en carta a **escala real 1:1**, la recortas, la envuelves en el tubo y marcas la curva.

## ¿Para quién es?

- **Soldadores, tuberos y herreros** que hacen derivaciones, estructuras y escapes.
- **Talleres y mantenimiento industrial** que repiten uniones de tubería.
- **Estudiantes y aficionados al DIY** que quieren su primera unión en T bien hecha.

No necesitas instalar nada: es una página web que funciona en el navegador.

## ¿Qué es la boca de pez?

Imagina un tubo que llega perpendicular a otro más grande. Si lo cortas recto, quedan huecos a los lados: el tubo principal es curvo y el ramal es recto. La boca de pez es el corte curvo que hace que la boca del ramal **abrace** al principal, con contacto en todo el perímetro. La plantilla es ese corte dibujado en plano: su ancho es la circunferencia del ramal desplegada (π × diámetro del ramal) y su altura es la profundidad del corte, que cambia a lo largo de la circunferencia según la geometría de la intersección.

## Cómo usarla

### 1. Medir
Mide el **diámetro exterior** de los dos tubos (con calibrador o cinta) y el **ángulo** entre ellos. 90° es una unión en T, perpendicular.

### 2. Generar
Escribe los valores en la página:
- **Diámetro del tubo principal:** 20 – 300 mm
- **Diámetro del tubo ramal:** 10 – 300 mm (es el tubo que se corta)
- **Ángulo entre los tubos:** 30° – 90°
- **Longitud del ramal:** solo para la vista 3D

Revisa la **vista previa de la plantilla**, la **simulación 3D** (arrastra para girar, rueda para zoom; la curva roja es la intersección) y la **tabla de medidas** (circunferencia, profundidad máxima y mínima, diámetros y ángulo).

### 3. Imprimir 1:1 y verificar el cuadrado de calibración
Pulsa **“Imprimir plantilla 1:1”** y en el diálogo de impresión elige:
- Tamaño de papel: **Carta (Letter)**
- Escala: **100 %** (desactiva “ajustar a la página”)
- Márgenes: los de la página (la plantilla ya está en milímetros reales)

En la primera página verás un **cuadrado de calibración**: **mide con regla que tenga exactamente 25.4 mm por lado**. Si no mide eso, la escala está mal y la plantilla no servirá: ajusta la escala de la impresora y vuelve a imprimir. **Nunca cortes con una plantilla sin verificar el cuadrado.**

### 4. Recortar
Recorta la plantilla por la curva. Si la plantilla no cupo en una carta, salió dividida en varias páginas: únelas por las **marcas de alineación (+)** de las esquinas, siguiendo la numeración de página.

### 5. Marcar y cortar el tubo
Envuelve la plantilla alrededor del tubo ramal, alinea la **línea central** con la cara que mirará al tubo principal y sujétala con cinta. Marca la curva sobre el tubo, corta por la línea, lima los bordes y **prueba el asiento en seco** sobre el tubo principal antes de soldar.

## Ejemplo

| Parámetro | Valor |
|---|---|
| Tubo principal | Ø 114.3 mm (4 in) |
| Tubo ramal | Ø 60.3 mm (2 in) |
| Ángulo | 90° (unión en T) |
| Circunferencia del ramal (ancho de la plantilla) | 189.4 mm |
| Profundidad máxima de corte | 8.6 mm |
| Profundidad mínima de corte | 0 mm |

Con esos valores la plantilla cabe en una sola hoja carta. Prueba también un ángulo de 45°: verás cómo la curva se vuelve asimétrica — es la geometría real, no un dibujo aproximado.

## Impresión en carta a escala real

- La plantilla se dibuja en **unidades físicas (mm)**, no en píxeles, y el CSS de impresión usa `@page size Letter`.
- Si el ancho (circunferencia del ramal) o la altura (profundidad de corte) superan el área útil de una carta (~190 × 260 mm), la plantilla se **divide automáticamente en varias páginas en mosaico**, con marcas de alineación y numeración, **sin reducir la escala**.
- En la vista de impresión solo sale la plantilla: los controles y la vista 3D no se imprimen.

## Limitaciones (honestas)

- La plantilla es **para el tubo ramal**: es ese tubo el que se recorta. El tubo principal no se corta.
- Si el **ramal es mayor que el principal**, la página muestra una advertencia: en algunos sectores el ramal envuelve al principal y la curva no tiene intersección exacta; en esos sectores se aproxima por el punto más cercano. Haz una prueba en un trozo sobrante antes de cortar la pieza definitiva.
- La herramienta calcula la geometría ideal de dos cilindros perfectos. Los tubos reales tienen tolerancias, óvalo y soldadura: **verifica siempre el asiento en seco** y ajusta con lima.
- La simulación 3D es **visual**: el ramal se construye a partir de la curva de corte calculada, pero no es un corte booleano (CSG) real.
- La precisión de la impresión depende de tu impresora: el cuadrado de calibración de 25.4 mm es la única garantía de escala real.

## Tecnologías

- **HTML + CSS + JavaScript** en un solo archivo (`index.html`), sin build ni backend.
- **Tailwind CSS** por CDN para el diseño.
- **Three.js 0.160.0** por CDN (con import map) para la simulación 3D con OrbitControls.
- **SVG** generado a partir de la geometría real de intersección de cilindros (1° por paso), no una imagen decorativa.
- Geometría verificada numéricamente: con 90° y diámetros iguales la profundidad máxima es el radio del principal y la curva es simétrica; con ramal mucho menor la curva es casi plana; con 45° es asimétrica.

## Cómo abrirla

### Local
```bash
# Opción 1: abre el archivo directamente
# Haz doble clic en index.html

# Opción 2: con un servidor local simple
python3 -m http.server 8000
# y abre http://localhost:8000
```

### GitHub Pages (URL prevista)
Si activas GitHub Pages en este repositorio (rama `main`, carpeta raíz), la página estará en:

**https://jesus-emmanuel-jimenez-carlos.github.io/generador-plantillas-tuberias/**

> ⚠️ Esa URL es la prevista según el nombre del repositorio; **aún no está activada** hasta que se configure GitHub Pages en el repositorio.

## Licencia

Licencia MIT — úsala, modifícala y compártela libremente. Ver el archivo `LICENSE` si se añade al repositorio.
