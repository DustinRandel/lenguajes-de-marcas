---
title: "CSS"
subtitulo: "UT2. Dosier de apuntes"
modulo: "0373. Lenguajes de marcas y sistemas de gestión de información"
curso: "2026-2027"
profesor: "Dustin Randel de Lara García"
centro: "Sant Josep Obrer"
ut: "UT2"
---

# Cómo usar este dosier {.nobreak}

En la UT1 escribiste documentos HTML: el navegador ya sabe qué es un título, qué es un párrafo y qué es una tabla. Ahora toca decidir **cómo se ven**. De eso se encarga CSS, y lo vas a usar en todo lo que queda de módulo.

Este dosier crece bloque a bloque a medida que avanzamos en clase. Léelo con el editor y el navegador abiertos: copia cada ejemplo, cambia un valor y mira qué pasa. Con F12, en el panel «Estilos», ves qué reglas se aplican a cada elemento y cuáles quedan tachadas.

<!-- Notas del profesor: bloque 1 a partir de «Introducción a CSS» (diapositivas «UT2. Presentación: Introducción a CSS») y del ejercicio «UT2. Ejercicio 1: Selectores». Bloque 2 con las diapositivas «UT2. Presentación: Propiedades básicas de CSS» y el ejercicio «UT2. Ejercicio 2: Web con propiedades básicas». Bloque 3, en enero, con el ejercicio «UT2. Ejercicio 3: Modelo de caja». -->

A lo largo del texto encontrarás estas cajas:

!!! definicion "Definición"
    Un término que tienes que saber explicar con tus propias palabras.

!!! ejemplo "Ejemplo"
    Un caso concreto con su código.

!!! predice "Predice"
    Un código para pensar cómo se verá antes de mirar el resultado.

!!! ojo "Ojo"
    Un error típico o una confusión frecuente.

!!! comprueba "Comprueba"
    Preguntas cortas al final de cada bloque. Si no sabes contestarlas sin mirar, vuelve a leer el bloque.

## Qué vas a aprender

Al terminar el **bloque 1** deberías ser capaz de:

- **Explicar** por qué se separa el contenido (HTML) de la presentación (CSS).
- **Escribir** reglas CSS con su selector y sus declaraciones, y comentarlas.
- **Enlazar** una hoja de estilos externa con `link` y saber cuándo usar las otras dos formas.
- **Elegir** el selector justo: etiqueta, clase, id, descendiente o agrupación.
- **Predecir** qué regla gana cuando varias afectan al mismo elemento: herencia, especificidad y orden.

Al terminar el **bloque 2** deberías ser capaz de:

- **Escribir** un color de varias formas y elegir una paleta de 3 a 5 colores que se lea bien.
- **Elegir** la letra con `font-family` y Google Fonts, su grosor y su tamaño en `rem`.
- **Dar formato** al texto y a los enlaces según su estado, en el orden LVHA.
- **Poner** bordes, esquinas redondeadas, imágenes de fondo y degradados.
- **Dar estilo** a una tabla y a un formulario.

Al terminar el **bloque 3** deberías ser capaz de:

- **Calcular** cuánto ocupa una caja de verdad: contenido, relleno, borde y margen, con `content-box` y con `border-box`.
- **Colocar** cajas con `margin`, `display`, `visibility` y `overflow`, sabiendo qué hueco deja cada una.

## Índice

| | Bloque |
|---|---|
| [1](#bloque-1-introduccion-a-css) | Introducción a CSS |
| [2](#bloque-2-propiedades-basicas) | Propiedades básicas |
| [3](#bloque-3-modelo-de-caja) | Modelo de caja |
| A | Glosario |
| B | Mapa resumen |
| C | Autoevaluación |

# Bloque 1. Introducción a CSS

## 1.1 Qué es CSS

HTML dice **qué es** cada cosa: esto es un título, esto es una lista, esto es un enlace. No dice de qué color es el título ni a qué distancia está la lista. Eso lo dice otro lenguaje que va aparte: CSS.

!!! definicion "Definición"
    **CSS** (*Cascading Style Sheets*, hojas de estilo en cascada) es el lenguaje que controla el aspecto visual de un documento HTML mediante **reglas**. HTML pone el contenido y CSS, la presentación.

Separar las dos cosas tiene ventajas claras:

- **Un mismo contenido, varias presentaciones.** Cambias la hoja de estilos y la página entera cambia de aspecto, sin tocar el HTML.
- **Un solo archivo para todo el sitio.** Si cien páginas usan la misma hoja de estilos, cambiar el color de los títulos es cambiar una línea.
- **HTML más limpio.** El documento solo tiene estructura y contenido, así que se lee y se mantiene mejor.

<figure><img src="imagenes/UT2-contenido-presentacion.png" alt="El mismo HTML con dos hojas de estilo distintas da dos páginas con aspecto distinto"></figure>

## 1.2 Anatomía de una regla

Una hoja de estilos es una lista de reglas. Cada regla tiene dos partes:

- El **selector**: a qué elementos del HTML se aplica.
- El **bloque de declaraciones**, entre llaves: una o más declaraciones separadas por punto y coma. Cada declaración es una **propiedad** y un **valor**, separados por dos puntos.

<figure><img src="imagenes/UT2-anatomia-regla.png" alt="Una regla CSS: el selector y, entre llaves, las declaraciones propiedad: valor"></figure>

!!! definicion "Definición"
    Una **regla CSS** es un selector seguido de un bloque de declaraciones `{ propiedad: valor; }`. El **selector** decide a qué elementos se aplica y las **declaraciones**, qué cambia y cómo.

```css
h1 {
    color: navy;        /* propiedad color, valor navy */
    text-align: center;
}
```

Los **comentarios** van entre `/*` y `*/` y pueden ocupar una línea o varias. El navegador los ignora: sirven para explicar el código o para desactivar una regla sin borrarla.

```css
/* Títulos de la portada */
h1 {
    color: navy;
}

/*
p {
    color: gray;
}
Esta regla está desactivada: el navegador no la lee.
*/
```

!!! ojo "Ojo"
    Si te olvidas un punto y coma, la declaración siguiente se rompe y el navegador la ignora sin avisar. Si algo no cambia, mira primero la puntuación.

## 1.3 Dónde se escribe el CSS

Hay tres sitios donde poner CSS. En un proyecto real casi siempre se usa el primero.

<figure><img src="imagenes/UT2-tres-formas.png" alt="Tres sitios donde escribir CSS: en el elemento, en el documento y en un archivo externo"></figure>

**Hoja de estilos externa.** Las reglas van en un archivo `.css` aparte y cada página lo enlaza con la etiqueta `link`, dentro del `head`. Es lo ideal cuando el mismo estilo se usa en más de una página: cambias un solo archivo y cambia todo el sitio. Además, se pueden cargar hojas distintas según algunas condiciones (por ejemplo, desde JavaScript o desde el propio HTML).

```html
<head>
    <meta charset="UTF-8">
    <title>Especial GOTY</title>
    <link rel="stylesheet" href="css/estilos.css">
</head>
```

La etiqueta `link` va siempre dentro del `head` y necesita dos atributos:

- `rel="stylesheet"`: le dice al navegador que lo enlazado es una hoja de estilos.
- `href`: la ruta del archivo. Las rutas relativas funcionan igual que en los enlaces y las imágenes de la UT1.

El archivo `.css` no necesita nada más que su extensión y las reglas: ni etiquetas ni cabecera.

**Hoja de estilos interna.** Las reglas van dentro del propio HTML, en una etiqueta `style` dentro del `head`. Sirve para una sola página o para hacer pruebas rápidas.

```html
<head>
    <style>
        body { background-color: black; }
        h1 { color: maroon; margin-left: 40px; }
    </style>
</head>
```

**Estilo en línea.** El atributo `style` en un elemento concreto: `<p style="color: red;">`. Solo afecta a ese elemento y hay que repetirlo en cada uno, así que casi nunca es buena idea.

!!! ojo "Ojo"
    Si enlazas la hoja y la página no cambia, lo más normal es que la ruta del `href` esté mal escrita. El navegador no avisa en pantalla: abre F12, pestaña «Red», y recarga la página. Si `estilos.css` sale en rojo con un error 404, revisa la ruta.

## 1.4 Selectores básicos

Los selectores sirven para «encontrar» los elementos del HTML a los que se aplica una regla: por su etiqueta, su clase, su id, su posición dentro de otros elementos y más.

!!! definicion "Definición"
    Un **selector** es el patrón que indica a qué elementos del documento se aplica una regla.

### Selector de etiqueta

Se aplica a **todos** los elementos de esa etiqueta. Se escribe con el nombre de la etiqueta: `p`, `h1`, `li`…

!!! predice "Predice"
    ```css
    p {
        text-align: center;
        color: red;
    }
    ```
    ```html
    <p>¡Buenos días, patatas frías!</p>
    <p>Otro párrafo</p>
    <div>Sección con texto</div>
    ```
    ¿Qué líneas salen rojas y centradas?

<figure><img src="imagenes/UT2-resultado-etiqueta.png" alt="Los dos párrafos salen rojos y centrados; el div no cambia"></figure>

Los dos párrafos cambian; el `div` no, porque no es un `p`.

### Selector de clase

Se aplica a los elementos que tienen ese valor en el atributo `class`. Se escribe con un punto delante: `.center`. Varios elementos pueden compartir la misma clase, aunque sean de etiquetas distintas.

!!! predice "Predice"
    ```css
    .center {
        text-align: center;
        color: red;
    }
    ```
    ```html
    <h1 class="center">Encabezado centrado</h1>
    <p class="center">Párrafo centrado.</p>
    <p>Párrafo 2</p>
    <p>Párrafo 3</p>
    ```
    ¿Qué elementos cambian?

<figure><img src="imagenes/UT2-resultado-clase.png" alt="El h1 y el primer párrafo, que tienen la clase center, salen rojos y centrados"></figure>

### Etiqueta con clase

Se puede limitar una clase a un tipo de elemento escribiendo la etiqueta y la clase juntas, sin espacio: `p.center` solo afecta a los `p` que tienen la clase `center`. Con el mismo HTML de antes:

```css
p.center {
    text-align: center;
    color: red;
}
```

<figure><img src="imagenes/UT2-resultado-etiqueta-clase.png" alt="Solo el párrafo con la clase center cambia; el h1 con la misma clase no"></figure>

El `h1` tiene la clase `center`, pero no es un `p`: no cambia.

### Selector de id

Se aplica al elemento que tiene ese valor en el atributo `id`. Se escribe con una almohadilla: `#para1`. Como un `id` no se puede repetir en la misma página, este selector se usa para un solo elemento.

!!! predice "Predice"
    ```css
    #para1 {
        text-align: center;
        color: red;
    }
    ```
    ```html
    <p id="para1">¡Buenos días, patatas frías!</p>
    <p>Otro párrafo</p>
    <p id="para2">Otro párrafo más</p>
    ```
    ¿Cuántos párrafos cambian?

<figure><img src="imagenes/UT2-resultado-id.png" alt="Solo el párrafo con id para1 sale rojo y centrado"></figure>

| Selector | Se escribe | Se aplica a |
|---|---|---|
| Etiqueta | `p` | Todos los `p` |
| Clase | `.center` | Todos los elementos con `class="center"` |
| Etiqueta con clase | `p.center` | Solo los `p` con `class="center"` |
| Id | `#para1` | El único elemento con `id="para1"` |

!!! ojo "Ojo"
    `p.center` (sin espacio) y `p .center` (con espacio) no son lo mismo. El primero es un `p` con clase `center`; el segundo, cualquier elemento con clase `center` que esté **dentro** de un `p`. Lo ves en el apartado siguiente.

## 1.5 Selector descendiente y agrupación

### Selector descendiente

A veces no quieres todos los párrafos, sino solo los que están dentro de algo. El **selector descendiente** (también llamado de limitación) escribe dos selectores separados por un espacio: el estilo se aplica al segundo solo si está dentro del primero, a cualquier profundidad.

!!! predice "Predice"
    ```css
    td p {
        color: red;
    }
    ```
    ```html
    <p>Este texto sale normal</p>
    <table>
        <tr>
            <td>Sale normal</td>
            <td><p>Sale de color rojo</p></td>
        </tr>
        <tr>
            <td>Sale normal</td>
            <td><h1>Sale normal</h1></td>
        </tr>
    </table>
    ```
    ¿Qué texto sale rojo?

<figure><img src="imagenes/UT2-resultado-descendiente.png" alt="Solo el párrafo que está dentro de una celda sale rojo"></figure>

Se pueden encadenar más niveles y mezclar cualquier tipo de selector:

```css
/* Párrafos dentro de un article que, a su vez, está dentro de una section */
section article p {
    color: red;
}

/* Elementos con la clase rojo que están dentro de una section */
section .rojo {
    color: red;
}

/* Párrafos con la clase premio dentro del elemento con id astro */
#astro p.premio {
    color: orange;
}
```

### Agrupación

Si varias reglas tienen exactamente las mismas declaraciones, se juntan en una sola separando los selectores con comas.

```css
/* En vez de repetir lo mismo tres veces… */
h1 { text-align: center; color: red; }
h2 { text-align: center; color: red; }
p  { text-align: center; color: red; }

/* …se agrupa */
h1, h2, p {
    text-align: center;
    color: red;
}
```

!!! ojo "Ojo"
    La coma y el espacio cambian el significado. `h1, p` son los `h1` **y** los `p`. `h1 p` son los `p` que están **dentro** de un `h1`.

!!! comprueba "Comprueba"
    1. ¿Qué selector usarías para los `li` que están dentro de un elemento con la clase `lista`?
    2. ¿Qué diferencia hay entre `.videojuego p` y `p.videojuego`?
    3. Escribe una sola regla que ponga en gris los `h2` y los `h3`.

## 1.6 Herencia

Las propiedades de texto pasan solas de un elemento a todo lo que lleva dentro: sus hijos, los hijos de sus hijos y así hasta el final. Funciona con cualquier elemento que contenga a otro, no solo con `div`: de `body` a `p`, de `ul` a `li`, de `p` a `strong`. Por eso la letra y el color de toda la página se ponen una sola vez, en `body`:

```css
body {
    color: #333;
    font-family: Arial;
}
```

Todos los títulos, párrafos y listas de la página salen en gris y en Arial, aunque no les hayas escrito ninguna regla.

!!! definicion "Definición"
    La **herencia** es el mecanismo por el que ciertos valores de propiedades CSS pasan automáticamente de un elemento a sus descendientes.

!!! predice "Predice"
    ```css
    .contenedor {
        color: blue;
        font-size: 20px;
    }

    .texto {
        color: red;
    }
    ```
    ```html
    <div class="contenedor">
        <p class="texto">Hola, mundo</p>
        <span>Yo no tengo clase</span>
    </div>
    ```
    ¿De qué color y tamaño sale cada línea?

<figure><img src="imagenes/UT2-resultado-herencia.png" alt="El párrafo sale rojo a 20 píxeles; el span sale azul a 20 píxeles"></figure>

Las dos líneas heredan el tamaño de 20px del contenedor. El `span` hereda también el azul, pero el párrafo sale rojo: tiene una regla propia, `.texto`, y **una declaración aplicada directamente al elemento gana siempre a lo que le llegaría por herencia**.

### Qué se hereda y qué no

No todas las propiedades se heredan. Para acordarte: lo que tiene que ver con el texto se hereda, y lo que tiene que ver con la caja, no.

| Se heredan (texto) | No se heredan (caja) |
|---|---|
| `color` | `margin` |
| `font-family`, `font-size`, `font-weight` | `padding` |
| `line-height` | `border` |
| `text-align` | `background` |
| `list-style` | `width`, `height` |
| | `display` |

Tiene sentido: si se heredara el borde, cada párrafo de una caja con borde tendría también el suyo.

!!! ojo "Ojo"
    El fondo parece que se hereda, pero no. Un elemento sin `background` es transparente y deja ver el fondo de su padre. Si le pones un fondo propio, tapa el del padre.

Si necesitas que una propiedad que no se hereda pase al hijo, dale el valor `inherit`: con `border: inherit;` el hijo copia el borde del padre.

En F12, en el panel de estilos del elemento, lo heredado sale en un bloque aparte con el título «Heredado de» y el elemento del que viene (por ejemplo, «Heredado de div.contenedor»). Así ves de dónde sale cada valor.

## 1.7 La cascada y la especificidad

En una hoja de estilos real es normal que varias reglas afecten al mismo elemento y digan cosas distintas. La **cascada** decide cuál gana.

!!! definicion "Definición"
    La **cascada** es el mecanismo que usa CSS para decidir qué declaración se aplica cuando varias reglas afectan a la misma propiedad de un mismo elemento. Mira, por este orden: qué declaraciones se aplican al elemento, la **especificidad** de sus selectores y el **orden de aparición**.

Vamos a seguir los tres pasos con este ejemplo. ¿De qué color sale el párrafo?

```html
<div id="contenedor">
    <p class="texto">Hola, mundo</p>
</div>
```

```css
p { color: blue; }
.texto { color: red; }
#contenedor p { color: green; }
#contenedor { color: yellow; }
h1 { color: orange; }
```

**Paso 1. ¿Qué declaraciones se aplican al párrafo?** El navegador busca todas las reglas cuyo selector coincide con el elemento:

- `p` coincide: es un párrafo.
- `.texto` coincide: tiene esa clase.
- `#contenedor p` coincide: es un párrafo dentro de `#contenedor`.
- `#contenedor` no selecciona el párrafo, sino el `div`. El párrafo solo recibiría el amarillo por herencia, y lo heredado es lo más débil de todo.
- `h1` no coincide.

Todavía no sabemos quién gana; solo que no será naranja.

**Paso 2. La especificidad.** Entre las reglas que coinciden, gana la más específica, la que apunta al elemento con más precisión:

- Lo heredado es lo menos específico.
- Una clase gana a una etiqueta.
- Un id gana a una clase.
- Al combinar selectores (descendiente, etiqueta con clase), se suman: el selector se vuelve aún más específico.

!!! definicion "Definición"
    La **especificidad** es el peso de un selector. Se cuenta con tres números (ids, clases, etiquetas) y se comparan de izquierda a derecha: gana el que tiene más ids; si empatan, el que tiene más clases; si empatan, el que tiene más etiquetas.

<figure><img src="imagenes/UT2-especificidad.png" alt="Etiqueta (0,0,1), clase (0,1,0), id (1,0,0) y el atributo style por encima"></figure>

Calculamos los candidatos del ejemplo, de más a menos específico:

| Selector | Ids | Clases | Etiquetas | Especificidad |
|---|---|---|---|---|
| `#contenedor p` | 1 | 0 | 1 | (1, 0, 1) **gana** |
| `.texto` | 0 | 1 | 0 | (0, 1, 0) |
| `p` | 0 | 0 | 1 | (0, 0, 1) |
| `#contenedor` (heredado) | | | | lo más débil |

<figure><img src="imagenes/UT2-resultado-cascada.png" alt="El párrafo sale verde"></figure>

El párrafo sale verde.

### `!important`

`!important` se escribe al final de una declaración, antes del punto y coma, y la pone por delante de todas las demás que den valor a esa propiedad. No importa la especificidad ni el orden, y gana incluso al estilo en línea.

```css
p { color: blue !important; }
.texto { color: red; }
#contenedor p { color: green; }
```

Con el mismo HTML de antes, el párrafo ahora sale **azul**. `p` solo vale (0, 0, 1) y `#contenedor p` vale (1, 0, 1), pero la declaración con `!important` pasa por delante.

Tres detalles:

- Afecta solo a esa declaración, no a toda la regla. En `p { color: blue !important; font-size: 20px; }`, el `font-size` sigue las normas de siempre.
- Si dos declaraciones llevan `!important`, entre ellas se decide como siempre: primero la especificidad y, si empatan, el orden.
- En F12, la declaración que pierde sale tachada, y así se ve que la ha pisado un `!important`.

**Cuándo tiene sentido.** Solo cuando necesitas pisar un CSS que no puedes cambiar. El caso típico es un framework como Bootstrap: una hoja de estilos ya hecha que enlazas antes de la tuya. Sus clases de utilidad (`text-danger`, `text-center`, `bg-light`, `d-none`…) llevan `!important` para que hagan siempre lo que dicen.

Tienes este HTML, con la clase `text-danger` de Bootstrap, que pinta el texto de rojo:

```html title="index.html"
<div class="ficha">
  <p class="text-danger">¡Oferta!</p>
</div>
```

Quieres que este párrafo salga negro y escribes una regla en tu hoja, enlazada después de la de Bootstrap:

```css title="bootstrap.min.css (no la puedes tocar)"
.text-danger { color: #dc3545 !important; }
```

```css title="css/estilos.css"
.ficha p { color: black; }
```

El texto sigue **rojo**. Tu regla es más específica, (0, 1, 1) contra (0, 1, 0), pero da igual: la de Bootstrap lleva `!important` y una declaración normal no le puede ganar. En F12 verás tu `color: black` tachado.

Para ganarle, tu declaración también tiene que llevar `!important`:

```css title="css/estilos.css"
.ficha p { color: black !important; }
```

Ahora sale **negro**. Las dos declaraciones llevan `!important` y entre ellas vuelve a mandar la especificidad: `.ficha p` gana a `.text-danger`.

El otro caso típico es un plugin que mete un `style="…"` en línea desde JavaScript: ningún selector le gana, solo un `!important`.

!!! ojo "Ojo"
    En tu propia hoja, no lo uses. Si una regla tuya no se aplica, mira en F12 qué la pisa y arregla el selector. Un `!important` tapa el problema y la próxima vez que quieras cambiar ese valor necesitarás otro: la hoja acaba llena y nadie entiende qué gana.

## 1.8 El orden de aparición

Si dos reglas empatan en especificidad, gana **la que aparece después** en la hoja de estilos (o en la última hoja enlazada, si hay varias).

Fíjate que en el ejemplo anterior `#contenedor` aparece después de `#contenedor p` y no gana: el orden solo decide cuando hay empate. Pero si añadimos al final una regla con el mismo selector:

!!! predice "Predice"
    ```css
    p { color: blue; }
    .texto { color: red; }
    #contenedor p { color: green; }
    #contenedor { color: yellow; }
    h1 { color: orange; }
    #contenedor p { color: yellow; }
    ```
    ¿Y ahora?

<figure><img src="imagenes/UT2-resultado-orden.png" alt="El párrafo sale amarillo"></figure>

Las dos reglas `#contenedor p` tienen la misma especificidad, (1, 0, 1), y la amarilla está después: gana por orden.

| Paso | Pregunta | Quién gana |
|---|---|---|
| 1 | ¿Qué reglas seleccionan al elemento? | Lo que lo selecciona directamente gana a lo heredado |
| 2 | ¿Cuál es más específica? | Más ids; si empatan, más clases; si empatan, más etiquetas |
| 3 | ¿Y si empatan? | La que aparece después |

### También entre hojas

El navegador junta todas las reglas, vengan del archivo `.css` o de un `<style>` de la propia página, y las compara igual: un selector pesa lo mismo esté donde esté. El sitio donde está la regla solo importa cuando empatan, porque gana la que el navegador lee después.

```css title="css/estilos.css"
p { color: blue; }
```

```html title="index.html"
<head>
    <link rel="stylesheet" href="css/estilos.css">
    <style>
        p { color: red; }
    </style>
</head>
```

Los párrafos salen rojos. Los dos selectores son `p`, con especificidad (0, 0, 1), y el `<style>` va después del `<link>`. Si pones el `<style>` antes del `<link>`, salen azules.

!!! ojo "Ojo"
    El estilo en línea, el atributo `style="…"`, es otra cosa: no es un selector y gana a cualquier regla, esté en el archivo que esté. Solo pierde contra `!important`.

!!! comprueba "Comprueba"
    1. Calcula la especificidad de `article.videojuego h3` y de `#bg3 h3`. ¿Cuál gana?
    2. Un párrafo dentro de un `div` azul tiene la regla `p { color: gray; }`. ¿De qué color sale y por qué?
    3. Escribes `.premio { color: gold; }` y, más abajo, `.premio { color: orange; }`. ¿Qué color sale? ¿Y si cambias el orden?
    4. En el `head` tienes primero un `<style>` con `h1 { color: green; }` y después el `<link>` a una hoja con `h1 { color: navy; }`. ¿De qué color sale el título? ¿Y si en el `<style>` pusieras `#portada h1 { color: green; }` (el `h1` está dentro de `#portada`)?
    5. Usas una plantilla con Bootstrap y un párrafo de la ficha tiene la clase `text-center`, que lo centra. Quieres que quede alineado a la izquierda, escribes `.ficha p { text-align: left; }` y sigue centrado. ¿Por qué? ¿Cómo lo arreglas si no puedes tocar el HTML? ¿Y si sí puedes?

# Bloque 2. Propiedades básicas

En el bloque 1 aprendiste a elegir elementos. Ahora toca decidir **qué cambias** en ellos: el color, la letra, el texto, los enlaces, los bordes, el fondo, las tablas y los formularios. Casi todos los ejemplos son de la web de una cafetería, el «Cafè de la Plaça».

## 2.1 Propiedad y valor

Cada declaración da un **valor** a una **propiedad** y acaba en punto y coma. Es la regla del bloque 1; lo que cambia en este bloque son las propiedades.

```css
h1 {
    color: #5A3825;
    font-size: 2.5rem;
}
```

Hay cientos de propiedades, pero para una web sencilla bastan unas veinte. Cuando no sepas qué valores acepta una, búscala en **MDN** (developer.mozilla.org), la referencia de CSS, también en español: escribe «mdn» y el nombre de la propiedad. Cada ficha explica para qué sirve, qué valores admite, con ejemplos, y a qué elementos se aplica, porque no todas valen para cualquier elemento.

## 2.2 El inspector (F12)

Con F12, o con clic derecho e «Inspeccionar», la pestaña «Estilos» muestra las reglas que afectan al elemento elegido:

- Arriba sale la regla más específica.
- Lo que otra regla pisa sale **tachado**.
- Abajo, en «Heredado de», lo que llega de un antepasado por herencia.

Así sabes qué regla gana sin adivinar. También puedes cambiar un valor ahí mismo para probarlo, pero el cambio se pierde al recargar: cuando te guste, cópialo a tu hoja.

## 2.3 Color y fondo

Una propiedad de color admite varias formas de escribir el mismo valor:

| Formato | Ejemplo | Cómo se lee |
|---|---|---|
| Nombre | `tomato` | Unos 140 nombres en inglés: `red`, `navy`, `brown`… |
| Hexadecimal | `#ff6347` | Pares RR, GG y BB, de `00` a `ff` |
| Hexadecimal corto | `#f00` | Cada cifra se repite: `#f00` es `#ff0000` |
| RGB | `rgb(255, 99, 71)` | Rojo, verde y azul, de 0 a 255 |
| RGBA | `rgba(255, 99, 71, 0.5)` | Como RGB, más la opacidad: de 0 (transparente) a 1 (opaco) |
| HSL | `hsl(9, 100%, 64%)` | Tono (0 a 360), saturación y luminosidad |

Todas las filas de la tabla, salvo la de transparencia, son el mismo color: el `tomato`. Lo más habitual es el hexadecimal, que es lo que te da el selector de color del editor.

<figure><img src="imagenes/UT2-colores-formatos.png" alt="El mismo color escrito con nombre, hexadecimal, rgb y hsl, y el mismo color con opacidad 0,5 sobre fondo blanco"></figure>

!!! definicion "Definición"
    Un **color en hexadecimal** es una almohadilla seguida de seis cifras en base 16 (`0` a `9` y `a` a `f`): las dos primeras son el rojo, las dos siguientes el verde y las dos últimas el azul. `#000000` es negro y `#ffffff` es blanco. Da igual escribir las letras en mayúscula o en minúscula.

!!! predice "Predice"
    ```css
    .a { color: #f00; }
    .b { color: rgb(0, 0, 255); }
    .c { color: rgba(0, 0, 0, 0.5); }
    ```
    ```html
    <p class="a">Texto A</p>
    <p class="b">Texto B</p>
    <p class="c">Texto C</p>
    ```
    ¿De qué color sale cada texto?

<figure><img src="imagenes/UT2-resultado-colores.png" alt="Texto A en rojo, texto B en azul y texto C en gris"></figure>

El tercero es negro al 50 % de opacidad, y sobre un fondo blanco eso se ve gris.

`color` pinta el texto y `background-color`, el fondo de la caja. Se eligen juntos: si cambias uno, mira que el otro se siga leyendo.

```css
body {
    background-color: #FFF8EE;
    color: #3B2A20;
}

header {
    background-color: #5A3825;
    color: #FFF8EE;
}
```

El `header` lleva sus propios colores; el resto de la página hereda el color de `body`.

### Una paleta de 3 a 5 colores

Antes de escribir colores, elige pocos y apúntalos en un comentario al principio de la hoja, con el código y dónde va cada uno. Así la página queda coherente:

```css
/* Paleta
   #5A3825  marrón: cabecera y títulos
   #FFF8EE  crema: fondo de la página
   #D9822B  naranja: enlaces y botón
   #3B2A20  casi negro: texto
*/
```

Texto oscuro sobre fondo claro, o al revés. Si un texto cuesta de leer, le falta contraste.

Si un color se repite mucho, también puedes guardarlo en una **variable CSS** y reutilizarla; cambiar la paleta es entonces cambiar una línea:

```css
:root {
    --naranja: #D9822B;
}

a {
    color: var(--naranja);
}
```

`:root` es el elemento raíz del documento, el `html`. Una variable declarada ahí se puede usar en cualquier regla con `var()`.

## 2.4 La familia de letra

En `font-family` escribes una lista de fuentes separadas por comas. El navegador usa la primera que tenga y, si no tiene ninguna, la **familia genérica** del final: `serif` (con remates, como Times), `sans-serif` (sin remates, como Arial) o `monospace`. Los nombres con espacios van entre comillas.

```css
body {
    font-family: "Open Sans", Arial, sans-serif;
}
```

### Fuentes de Google Fonts

Una fuente que solo tienes en tu ordenador no se verá en el de otra persona. Con **Google Fonts** el navegador la descarga. En fonts.google.com eliges la fuente, pulsas «Get font» y «Get embed code», y copias el `link` en el `head`, antes de tu hoja:

```html
<link href="https://fonts.googleapis.com/css2?family=Lora:wght@400;700&family=Open+Sans&display=swap" rel="stylesheet">
<link rel="stylesheet" href="css/estilos.css">
```

Con dos fuentes, Google da un solo enlace con las dos. Después las usas en tu hoja, cada una con su reserva:

```css
h1, h2 {
    font-family: "Lora", Georgia, serif;
}

body {
    font-family: "Open Sans", Arial, sans-serif;
}
```

Una fuente para los títulos y otra para el texto es suficiente; con más, la página se ve recargada.

## 2.5 Estilo y grosor

`font-style: italic` pone cursiva y `font-style: normal` la quita. `font-weight` va de 100 a 900: 400 es normal y 700, negrita (`bold`). Los títulos salen en negrita por defecto; con 400 se quita.

```css
h2 {
    font-weight: 400;
}

.lema {
    font-style: italic;
}
```

!!! ojo "Ojo"
    Si la fuente es de Google Fonts, en el `link` hay que pedir los grosores que uses, como el `Lora:wght@400;700` del apartado anterior. Si solo pides el 400, la negrita la improvisa el navegador engordando las letras, y se nota.

## 2.6 Tamaño y unidades

`font-size` da el tamaño de la letra. Para la letra se usa `rem`: `1rem` es la letra del `html`, 16 px si no se cambia.

```css
h1 { font-size: 2.5rem; }   /* 40 px */
h2 { font-size: 1.5rem; }   /* 24 px */
p  { font-size: 1rem; }     /* 16 px */
```

Si el usuario agranda la letra en su navegador, todo lo que va en `rem` crece con ella.

Casi todas las propiedades que miden algo (tamaño de letra, anchos, bordes) necesitan un número con su **unidad**. Hay dos tipos.

**Absolutas.** Su tamaño no depende de nada. En pantalla se usa casi siempre `px` (píxeles). Existen también `cm`, `mm`, `in`, `pt` y `pc`, pensadas para imprimir.

**Relativas.** Se calculan a partir de otra medida:

| Unidad | Relativa a | Ejemplo |
|---|---|---|
| `%` | La medida del elemento padre | `width: 50%` |
| `em` | El tamaño de letra del elemento (en `font-size`, el del padre) | `font-size: 2em` |
| `rem` | El tamaño de letra del `html` (16 px si no lo cambias) | `font-size: 1.5rem` |
| `vw` | El 1 % del ancho de la ventana | `width: 90vw` |
| `vh` | El 1 % del alto de la ventana | `height: 20vh` |

!!! ejemplo "Ejemplo"
    Un `div` con `font-size: 12px` contiene tres párrafos, cada uno con una unidad distinta:

    ```css
    div { font-size: 12px; }
    .a  { font-size: 2em; }
    .b  { font-size: 1rem; }
    .c  { font-size: 150%; }
    ```

    | Párrafo | Valor | Tamaño final | Cálculo |
    |---|---|---|---|
    | A | `2em` | 24 px | 2 × 12 |
    | B | `1rem` | 16 px | 1 × 16, el tamaño del `html` |
    | C | `150%` | 18 px | 1,5 × 12 |

<figure><img src="imagenes/UT2-resultado-unidades.png" alt="Tres párrafos dentro de un div de 12 píxeles: el A mide 24 píxeles, el B 16 y el C 18"></figure>

Con `em` hay una trampa: **se acumula**. Cada elemento calcula su tamaño a partir del de su padre, que a su vez ya se había calculado a partir del suyo.

!!! predice "Predice"
    ```css
    .nivel { font-size: 1.5em; }
    ```
    ```html
    <div class="nivel">Nivel 1
        <div class="nivel">Nivel 2
            <div class="nivel">Nivel 3</div>
        </div>
    </div>
    ```
    El `body` tiene 16 px. ¿Cuántos píxeles mide la letra de cada nivel? ¿Y si la regla fuera `font-size: 1.5rem`?

<figure><img src="imagenes/UT2-resultado-em-rem.png" alt="Con em la letra crece a 24, 36 y 54 píxeles; con rem los tres niveles miden 24 píxeles"></figure>

Con `em` salen 24, 36 y 54 px: cada nivel multiplica por 1,5 el del anterior. Con `rem` los tres miden 24 px, porque todos miran al `html`.

### Qué unidad usar

| Unidad | Para qué | Ejemplo |
|---|---|---|
| `rem` | El tamaño de la letra | `font-size: 1.5rem;` |
| `px` | Bordes y detalles finos, que no deben crecer | `border: 2px solid #5A3825;` |
| `%` | Medidas que dependen del padre | `width: 100%;` |
| `vw`, `vh` | Algo del tamaño de la ventana, como una portada que la llena | `height: 100vh;` |

## 2.7 Propiedades de texto

| Propiedad | Para qué sirve | Ejemplo |
|---|---|---|
| `text-align` | Alineación: `left`, `center`, `right` o `justify` | `text-align: center;` |
| `text-transform` | Mayúsculas (`uppercase`) o inicial en mayúscula (`capitalize`) | `text-transform: uppercase;` |
| `text-decoration` | Subrayado (`underline`) o nada (`none`) | `text-decoration: underline;` |
| `text-shadow` | Sombra: desplazamiento x, desplazamiento y, desenfoque y color | `text-shadow: 2px 2px 0 #D9822B;` |
| `font-variant` | Versalitas: mayúsculas del tamaño de una minúscula | `font-variant: small-caps;` |
| `line-height` | Altura de cada línea | `line-height: 1.5;` |

`text-transform` cambia las mayúsculas sin tocar el HTML: en el código sigue escrito «Nuestra carta» aunque se vea «NUESTRA CARTA». Un `line-height` sin unidad, como `1.5`, significa «una vez y media el tamaño de la letra» y se adapta si cambias el `font-size`.

!!! ojo "Ojo"
    `text-align: justify` en una columna estrecha deja huecos grandes entre palabras. Úsalo solo en textos anchos.

!!! predice "Predice"
    ```css
    h2 { text-transform: uppercase; }
    .genero { font-style: italic; font-weight: bold; }
    .premio { text-decoration: underline; }
    ```
    ```html
    <h2>Astro Bot</h2>
    <p class="genero">Plataformas</p>
    <p class="premio">Ganador del GOTY 2024</p>
    ```
    ¿Qué cambia en cada elemento?

<figure><img src="imagenes/UT2-resultado-texto.png" alt="El título en mayúsculas, el género en negrita cursiva y el premio subrayado"></figure>

## 2.8 Enlaces

Un enlace cambia de aspecto según su **estado**. Cada estado tiene su propio selector, que se escribe con dos puntos después de la etiqueta.

!!! definicion "Definición"
    Una **pseudoclase** es una palabra que se añade a un selector, detrás de dos puntos, para elegir los elementos solo cuando están en cierto estado. `a:hover` elige los enlaces que tienen el ratón encima.

```css
a:link    { color: #0f766e; }                              /* sin visitar */
a:visited { color: #6d28d9; }                              /* ya visitado */
a:hover   { color: #c2750f; text-decoration: underline; }  /* ratón encima */
a:active  { color: #b91c1c; }                              /* mientras se pulsa */
```

<figure><img src="imagenes/UT2-resultado-enlaces.png" alt="Los cuatro estados de un enlace con cuatro colores distintos"></figure>

### El orden importa: LVHA

Una pseudoclase pesa como una clase, así que las cuatro reglas tienen la misma especificidad, (0, 1, 1), y el empate lo decide el orden de aparición del apartado 1.8. Escríbelas siempre en este orden: **L**ink, **V**isited, **H**over y **A**ctive. Para recordarlo, «LoVe HAte».

!!! ojo "Ojo"
    Este orden está mal:

    ```css
    a:link    { color: #D9822B; }
    a:hover   { color: #5A3825; }
    a:visited { color: #8A5A3B; }
    ```

    Un enlace que ya has visitado cumple `:hover` y `:visited` a la vez. Como `:visited` va después, gana, y el ratón encima no cambia nada. `:hover` tiene que ir detrás de `:link` y `:visited`.

### text-decoration

`text-decoration: none` quita el subrayado y `underline` lo pone:

```css
a:link {
    color: #D9822B;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

Dentro de un párrafo, el subrayado es lo que dice que eso se puede pulsar. Si lo quitas, el enlace necesita otra pista, como un color distinto o un fondo. En un menú, donde el enlace ya parece un botón, sí se puede quitar.

### Los enlaces del menú

Con el selector descendiente del bloque 1, los enlaces del `nav` llevan su propio estilo y los demás no cambian:

```css
nav a:link,
nav a:visited {
    color: #FFF8EE;
    background-color: #D9822B;
    text-decoration: none;
}

nav a:hover {
    background-color: #3B2A20;
}
```

<figure><img src="imagenes/UT2-resultado-menu.png" alt="El menú de la cafetería sin estilo, con los enlaces azules y subrayados sobre fondo marrón, y con estilo, con fondo naranja y «Horario» en marrón oscuro con el ratón encima"></figure>

Con el ratón encima cambia el fondo, y eso se nota a la primera.

## 2.9 Bordes

Un borde se define con tres propiedades: `border-width` (ancho), `border-style` (estilo: `solid`, `dashed`, `dotted` o `double`) y `border-color`. Casi siempre se escriben juntas con `border`, en una sola línea y en cualquier orden:

```css
.aviso {
    border: 2px dashed #D9822B;
}
```

Para un solo lado están `border-top`, `border-right`, `border-bottom` y `border-left`. El de abajo va muy bien para separar las filas de una tabla:

```css
td {
    border-bottom: 1px solid #C9BFAE;
}
```

!!! ojo "Ojo"
    El estilo es obligatorio. Por defecto vale `none`, así que con `border-width: 2px; border-color: #D9822B;` no aparece ningún borde.

`border-radius` redondea las esquinas: cuanto más grande el valor, más redonda. Con `50%`, una imagen cuadrada queda como un círculo.

```css
.aviso { border-radius: 10px; }
button { border-radius: 20px; }
img    { border-radius: 50%; }
```

<figure><img src="imagenes/UT2-resultado-bordes.png" alt="Un aviso con borde discontinuo naranja y esquinas redondeadas, un botón naranja muy redondeado y una imagen cuadrada convertida en círculo"></figure>

## 2.10 Imágenes de fondo

`background-image` pone una imagen de fondo en una caja. La ruta de `url()` se escribe **desde la hoja de estilos**, no desde el HTML:

```css
footer {
    background-image: url("../img/granos.png");
}
```

```text
index.html
css/estilos.css      aquí está la hoja
img/granos.png       ../ sale de css y entra en img
```

!!! ojo "Ojo"
    Escribir `url("img/granos.png")` es el error más frecuente: el navegador busca `css/img/granos.png`, que no existe, y no avisa. En F12 la ruta sale marcada.

| Propiedad | Para qué sirve |
|---|---|
| `background-repeat` | `repeat` (por defecto), `repeat-x`, `repeat-y` o `no-repeat` |
| `background-size` | `cover` cubre toda la caja y puede recortar; `contain` la muestra entera y puede dejar huecos |
| `background-position` | Qué parte queda a la vista: `top`, `center`, `bottom`… |

Una textura pequeña está hecha para repetirse; una foto, no. Para una foto de cabecera:

```css
header {
    background-color: #5A3825;
    background-image: url("../img/terraza.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
```

<figure><img src="imagenes/UT2-resultado-fondos.png" alt="La misma imagen de fondo en una caja con repeat, con no-repeat, con cover y con contain"></figure>

La imagen de la izquierda se repite por defecto hasta llenar la caja. Las otras tres usan `no-repeat`; la de `cover` rellena la caja entera y recorta lo que sobra, y la de `contain` se ve entera y deja huecos de color.

Con `background` puedes escribir varias a la vez:

```css
body {
    background: #FFF8EE url("../img/granos.png") no-repeat right top;
}
```

!!! ojo "Ojo"
    Si pones una imagen de fondo, ponle también un `background-color` parecido, como en la cabecera de arriba. Mientras la imagen carga, o si falla la ruta, el texto sigue leyéndose.

### Degradados

Un **degradado** es una imagen que pasa de un color a otro, así que va en `background-image`. Sin dirección va de arriba abajo; con `to right`, de izquierda a derecha. Se pueden poner más de dos colores.

```css
header {
    background-image: linear-gradient(#5A3825, #D9822B);
}

footer {
    background-image: linear-gradient(to right, #5A3825, #D9822B);
}
```

<figure><img src="imagenes/UT2-resultado-degradado.png" alt="Un degradado de marrón a naranja de arriba abajo y otro de izquierda a derecha"></figure>

Sirve de fondo para una cabecera sin necesidad de foto. Comprueba que el texto se lea en los dos extremos.

## 2.11 Tablas

Si solo pones `border` a las celdas, cada celda y la tabla tienen su propio borde y salen líneas dobles. `border-collapse: collapse` las junta en una:

```css
table {
    border-collapse: collapse;
}

th, td {
    border: 1px solid #C9BFAE;
    padding: 8px;
}
```

`padding` es el espacio entre el texto y el borde de la celda. Lo verás a fondo en el bloque 3, pero en una tabla ya hace falta.

La fila de cabecera se distingue mejor si los `th` tienen otro aspecto que los `td`. Son selectores de etiqueta normales:

```css
th {
    background-color: #5A3825;
    color: #FFF8EE;
    text-align: left;
}

td {
    border-bottom: 1px solid #C9BFAE;
}
```

Los `th` salen centrados y en negrita por defecto; con `text-align: left` quedan alineados con los datos.

Para pintar las filas alternas se usa `:nth-child`, una pseudoclase que elige un elemento según su posición entre sus hermanos: `even` son las posiciones pares (2, 4, 6…) y `odd`, las impares (1, 3, 5…).

```css
tr:nth-child(even) td {
    background-color: #F3E7D9;
}
```

<figure><img src="imagenes/UT2-resultado-tabla.png" alt="La carta de la cafetería en una tabla solo con bordes, con líneas dobles, y la misma tabla con collapse, cabecera marrón y filas pares de color crema"></figure>

La fila de los `th` también cuenta, y es la 1. La regla va al `td` porque es la celda la que lleva el fondo. No es obligatorio, pero en una tabla larga ayuda a seguir una fila con la vista.

## 2.12 Formularios

Los `input` y los `select` traen un borde gris y una letra pequeña del navegador, porque **no heredan la letra** de la página. Con `font-family: inherit` la toman del padre:

```css
input, select {
    border: 2px solid #C9BFAE;
    border-radius: 6px;
    font-family: inherit;
    font-size: 1rem;
}
```

`:focus` es el estado del campo en el que está el cursor. El campo en el que se escribe tiene que notarse:

```css
input:focus {
    border-color: #5A3825;
    outline: none;
}
```

!!! ojo "Ojo"
    `outline: none` quita el contorno que el navegador pone al campo activo. Si no pones otra señal, como el cambio de color del borde de aquí, quien usa el teclado no sabe en qué campo está.

El botón por defecto es gris y con borde. Se le cambia el fondo y el color, se le quita el borde y se le da un `:hover`:

```css
button {
    background-color: #D9822B;
    color: #FFFFFF;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background-color: #5A3825;
}
```

`cursor: pointer` pone la mano al pasar por encima, como en un enlace.

<figure><img src="imagenes/UT2-resultado-formulario.png" alt="Un campo y un botón sin estilo, los mismos con estilo, y el campo con el borde marrón al escribir y el botón marrón con el ratón encima"></figure>

!!! comprueba "Comprueba"
    1. Escribe el color `#ff6347` como `rgb()` y escribe `#0000ff` en su forma corta.
    2. Elige una paleta de cuatro colores para la web de una librería y apúntala en un comentario, con el uso de cada color.
    3. Escribe lo necesario para usar la fuente Lora de Google Fonts en los títulos, con una reserva. ¿Dónde va el `link`?
    4. Un `div` tiene `font-size: 20px` y un párrafo dentro, `font-size: 1.5em`. ¿Cuántos píxeles mide su letra? ¿Y con `1.5rem`?
    5. Haz que los enlaces del `nav` no estén subrayados y cambien de fondo al pasar el ratón. ¿En qué orden van `:link`, `:visited`, `:hover` y `:active`, y por qué?
    6. Escribes `border-width: 3px; border-color: red;` y no sale ningún borde. ¿Qué falta? Escríbelo en una línea con `border`.
    7. Tu hoja está en `css/` y la foto en `img/`. ¿Qué pones en `url()`? ¿Qué diferencia hay entre `background-size: cover` y `contain`?
    8. Una tabla sale con líneas dobles. ¿Qué propiedad lo arregla? Escribe la regla que pinta de gris claro las filas impares.
    9. ¿Por qué no basta con poner `outline: none` en `input:focus`?

# Bloque 3. Modelo de caja

En el bloque 2 cambiaste el aspecto de cada elemento. Ahora toca el **espacio**: cuánto ocupa cada caja, cómo se separa de las demás y cómo se coloca respecto a las otras.

## 3.1 El modelo de caja

Para el navegador, todo elemento es una caja rectangular, aunque sea un párrafo o un enlace. Entender sus capas es lo que te permite colocar cosas sin ir a ciegas.

!!! definicion "Definición"
    El **modelo de caja** describe que cada elemento se dibuja como una caja con cuatro capas, de dentro hacia fuera: el **contenido**, el **relleno** (`padding`, espacio entre el contenido y el borde), el **borde** (`border`) y el **margen** (`margin`, espacio exterior que separa la caja de las demás).

<figure><img src="imagenes/UT2-modelo-caja.png" alt="Una caja con sus capas: contenido, relleno, borde y margen, con el margen en naranja, el borde en amarillo, el relleno en verde y el contenido en azul"></figure>

```css
.tarjeta {
    width: 300px;
    padding: 20px;
    border: 5px solid #0f766e;
    margin: 16px;
}
```

El borde es el del apartado 2.9: ancho, estilo y color, normalmente con `border`.

El **fondo** (`background`) se pinta debajo del contenido, del relleno y del borde. Nunca llega al margen: el margen siempre es transparente.

!!! ejemplo "Ejemplo"
    Cada capa se puede escribir por lados: `padding-top`, `padding-right`, `padding-bottom` y `padding-left`. Y lo mismo con `margin-…` y `border-…`:

    ```css
    .aviso {
        border-left: 6px solid #c2750f;
        padding-left: 12px;
    }
    ```

En F12, pasando el ratón por un elemento del panel «Elementos» (o mirando la pestaña «Calculado») ves esas capas pintadas con los mismos colores del dibujo. Es la mejor forma de saber de dónde sale cada hueco.

## 3.2 Tamaño de la caja

`width` y `height` dan el ancho y el alto del **contenido**. Con `max-width` y `min-width` (y `max-height`, `min-height`) pones límites: la caja crece o se encoge dentro de ese rango. Con `auto`, que es el valor por defecto, el navegador lo calcula: un elemento de bloque ocupa todo el ancho disponible y toma el alto que necesite su contenido.

```css
.recuadro {
    width: 50%;
    max-width: 400px;
    min-width: 200px;
}
```

### box-sizing: cuánto ocupa una caja de verdad

Por defecto, `width` mide solo el contenido, y el relleno y el borde se suman por fuera. Ese es el valor `content-box`. Con `border-box`, el `width` incluye contenido, relleno y borde.

!!! predice "Predice"
    ```css
    .a {
        width: 300px;
        padding: 20px;
        border: 5px solid #0f766e;
        box-sizing: content-box;
    }
    .b {
        width: 300px;
        padding: 20px;
        border: 5px solid #0f766e;
        box-sizing: border-box;
    }
    ```
    ¿Cuántos píxeles ocupa en horizontal cada caja, sin contar el margen? Escribe los dos números con su cálculo y compruébalo en F12.

<figure><img src="imagenes/UT2-box-sizing.png" alt="Dos cajas con el mismo width de 300 píxeles: la de content-box mide 350 píxeles en total y la de border-box mide 300"></figure>

Con `content-box`: 300 + 20 + 20 + 5 + 5 = **350 px**. Con `border-box`: **300 px**, y es el contenido el que se encoge a 250 px.

Casi todos los proyectos aplican `border-box` a todo, para que `width` sea lo que la caja ocupa de verdad:

```css
* {
    box-sizing: border-box;
}
```

El selector `*` es el **selector universal**: elige todos los elementos de la página.

!!! ojo "Ojo"
    Con `content-box`, una caja de `width: 100%` con `padding` se sale de su contenedor, porque el relleno y el borde se suman al 100 %. Es la causa más típica de una barra de desplazamiento horizontal que nadie ha pedido.

## 3.3 Márgenes y relleno

`margin` y `padding` aceptan de uno a cuatro valores:

| Escritura | Significado |
|---|---|
| `margin: 10px` | Los cuatro lados |
| `margin: 10px 20px` | Arriba y abajo 10, izquierda y derecha 20 |
| `margin: 10px 20px 5px` | Arriba 10, izquierda y derecha 20, abajo 5 |
| `margin: 10px 20px 5px 0` | Arriba, derecha, abajo, izquierda (en el sentido del reloj) |

Para **centrar una caja horizontalmente** se le da un ancho y márgenes laterales `auto`: el navegador reparte el espacio sobrante a los dos lados. Lo normal es `margin: 0 auto`.

```css
.escaparate {
    width: 600px;
    margin: 0 auto;
}
```

Sin `width` no hay nada que centrar: un elemento de bloque ya ocupa todo el ancho.

Los márgenes verticales tienen una rareza: cuando dos cajas están una debajo de otra, sus márgenes **se solapan** y se queda el mayor. Los márgenes laterales y el relleno no se solapan nunca.

!!! predice "Predice"
    ```css
    .a { margin-bottom: 20px; }
    .b { margin-top: 30px; }
    ```
    Dos cajas seguidas, la `a` y debajo la `b`. ¿Qué distancia hay entre ellas?

<figure><img src="imagenes/UT2-margenes-solapados.png" alt="Dos cajas con margen inferior de 20 píxeles y superior de 30, separadas por 30 píxeles y no por 50"></figure>

Hay 30 px de separación, no 50: se queda el mayor de los dos márgenes.

## 3.4 La propiedad display

`display` define qué tipo de caja es un elemento y, con eso, cómo se coloca respecto a los demás.

| Valor | Comportamiento |
|---|---|
| `block` | Ocupa todo el ancho y empieza en línea nueva. Respeta `width`, `height` y los márgenes |
| `inline` | Se coloca en la línea, junto al texto. Ignora `width` y `height`, y su margen y relleno verticales no empujan a los vecinos |
| `inline-block` | Va en línea, pero respeta `width` y `height` |
| `none` | El elemento desaparece y no ocupa sitio |

Los `p`, `div` y `h1` son de tipo `block` por defecto, y los `span` y `a` son `inline`. Con `display` puedes cambiar cualquiera de ellos. Los valores `flex` y `grid`, con los que se coloca todo un conjunto de cajas, los verás en la UT3.

!!! predice "Predice"
    ```css
    .sello {
        width: 120px;
        padding: 8px 12px;
        border: 2px solid #0f766e;
    }
    .uno  { display: block; }
    .dos  { display: inline; }
    .tres { display: inline-block; }
    ```
    ```html
    <span class="sello uno">Novedad</span>
    <span class="sello dos">Oferta</span>
    <span class="sello tres">Clásico</span>
    ```
    ¿Cuál de los tres respeta el `width`? ¿Cuál empieza en línea nueva?

<figure><img src="imagenes/UT2-resultado-display.png" alt="Tres sellos: el block ocupa su propia línea con 120 píxeles de ancho, el inline mide lo que su texto y el inline-block mide 120 píxeles y va en línea"></figure>

El `block` y el `inline-block` respetan los 120 px, pero solo el `block` ocupa su propia línea. El `inline` mide lo que mida su texto y no hace caso del `width`.

## 3.5 Ocultar y recortar: visibility y overflow

Hay dos formas de ocultar un elemento y no hacen lo mismo:

- `display: none` lo quita de la página: no se ve y **no deja hueco**.
- `visibility: hidden` lo hace invisible, pero **conserva su hueco**.

!!! predice "Predice"
    ```html
    <h2>Uno</h2>
    <h2 class="oculto">Dos</h2>
    <h2>Tres</h2>
    ```
    Si `.oculto` es `visibility: hidden`, ¿sube el `h2` «Tres»? ¿Y si es `display: none`?

<figure><img src="imagenes/UT2-resultado-ocultar.png" alt="Tres títulos: sin ocultar, con visibility hidden dejando un hueco y con display none sin hueco"></figure>

Con `visibility: hidden` el «Tres» se queda donde estaba; con `display: none` sube a ocupar el sitio del «Dos».

Cuando el contenido **no cabe** en su caja (porque la caja tiene un alto fijo, por ejemplo), `overflow` decide qué pasa con lo que sobra:

| Valor | Efecto |
|---|---|
| `visible` | El contenido se sale por fuera (por defecto) |
| `hidden` | Se oculta lo que no cabe |
| `scroll` | Barras de desplazamiento siempre |
| `auto` | Barras solo si hacen falta |

<figure><img src="imagenes/UT2-resultado-overflow.png" alt="Cuatro cajas de 160 por 70 píxeles con el mismo texto largo y los cuatro valores de overflow"></figure>

!!! ojo "Ojo"
    `overflow: hidden` no avisa de que ha cortado algo: si un texto «desaparece» de una caja de alto fijo, es lo primero que hay que mirar. Casi siempre es mejor no fijar el alto y dejar que la caja crezca con su contenido.

!!! comprueba "Comprueba"
    1. Calcula el ancho total de una caja con `width: 200px; padding: 10px; border: 2px solid; box-sizing: content-box;`. ¿Y con `border-box`?
    2. ¿Cómo centras horizontalmente una caja de ancho fijo? ¿Por qué no funciona si no tiene `width`?
    3. Una caja tiene `margin-bottom: 25px` y la que va justo debajo, `margin-top: 15px`. ¿Cuántos píxeles las separan?
    4. Crea tres `span` con `padding: 10px` y borde. ¿Se respeta el relleno vertical con `inline`? ¿Y con `inline-block`?
    5. Un `div` de 100 × 100 px contiene un texto largo. Pruébalo con los cuatro valores de `overflow` y anota la diferencia.
    6. ¿Cuándo usarías `visibility: hidden` en vez de `display: none`?

# Anexo A. Glosario

| Término | Significado |
|---|---|
| CSS | Lenguaje que controla el aspecto visual de un documento HTML. |
| Regla | Un selector y un bloque de declaraciones entre llaves. |
| Declaración | Una propiedad y su valor, `propiedad: valor;`. |
| Selector | Patrón que indica a qué elementos se aplica una regla. |
| Hoja externa | Archivo `.css` enlazado desde el `head` con `link`. |
| Selector descendiente | Dos selectores separados por un espacio: el segundo, solo si está dentro del primero. |
| Herencia | Paso automático de algunas propiedades del padre a sus descendientes. |
| Cascada | Mecanismo que decide qué declaración se aplica cuando varias chocan. |
| Especificidad | Peso de un selector, contado en ids, clases y etiquetas. |
| `!important` | Marca que pone una declaración por delante de todas las demás. Solo para pisar CSS que no puedes cambiar. |
| Color hexadecimal | Almohadilla y seis cifras en base 16: rojo, verde y azul, de dos en dos. |
| Unidad relativa | Medida que se calcula a partir de otra: `%`, `em`, `rem`, `vw` o `vh`. |
| `rem` | Unidad relativa al tamaño de letra del `html`. No se acumula. |
| `em` | Unidad relativa al tamaño de letra del elemento (en `font-size`, el del padre). Se acumula. |
| Paleta | Los 3 a 5 colores que usa una web, apuntados en un comentario al principio de la hoja. |
| Familia genérica | Tipo de letra de reserva al final de `font-family`: `serif`, `sans-serif` o `monospace`. |
| Google Fonts | Servicio de fuentes que el navegador descarga con un `link` en el `head`, para que se vean en cualquier ordenador. |
| Pseudoclase | Palabra tras dos puntos que elige un elemento según su estado, como `:hover`. |
| LVHA | Orden de las reglas de un enlace: `:link`, `:visited`, `:hover` y `:active`. |
| Degradado | Imagen que pasa de un color a otro. Se escribe con `linear-gradient()` en `background-image`. |
| `border-collapse` | Con `collapse`, junta en una sola línea los bordes de las celdas de una tabla. |
| `:nth-child` | Pseudoclase que elige un elemento por su posición entre sus hermanos: `even` las pares y `odd` las impares. |
| `:focus` | Estado del campo de un formulario en el que está el cursor. |
| Modelo de caja | Contenido, relleno, borde y margen de cada elemento. |
| Relleno (`padding`) | Espacio entre el contenido y el borde. |
| Margen (`margin`) | Espacio exterior que separa una caja de las demás. |
| `box-sizing` | Decide si `width` mide solo el contenido (`content-box`) o incluye relleno y borde (`border-box`). |
| Solape de márgenes | Los márgenes verticales de dos cajas seguidas no se suman: se queda el mayor. |
| `display` | Tipo de caja de un elemento: `block`, `inline`, `inline-block` o `none`. |
| Desbordamiento | Contenido que no cabe en su caja. Se controla con `overflow`. |

# Anexo B. Mapa resumen

```text
Regla:        selector { propiedad: valor; propiedad: valor; }
Dónde:        archivo .css + <link rel="stylesheet" href="...">   (lo normal)
              <style> en el head  |  atributo style                (casi nunca)
Selectores:   p  .clase  p.clase  #id  section p  h1, h2
Quién gana:   1. lo que selecciona el elemento > lo heredado
              2. más específico: ids > clases > etiquetas
              3. si empatan, el que aparece después
Color:        nombre  |  #RRGGBB  |  rgb(r, g, b)  |  rgba(r, g, b, opacidad)
              color el texto, background-color el fondo, paleta de 3 a 5 colores
Letra:        font-family: "Open Sans", Arial, sans-serif;   Google Fonts: link antes de tu hoja
              font-style: italic;   font-weight: 400 normal, 700 negrita
Unidades:     rem la letra  |  px bordes  |  % del padre  |  em letra del padre (se acumula)
Texto:        text-align, text-transform, text-decoration, text-shadow, font-variant, line-height
Enlaces:      a:link, a:visited, a:hover, a:active, en ese orden (LVHA)
Bordes:       border: 2px solid #5A3825;   border-radius: 10px;
Fondos:       url("../img/foto.jpg")  |  no-repeat  |  cover  |  center  |  linear-gradient()
Tablas:       border-collapse: collapse;   th distinto de td;   tr:nth-child(even) td
Formularios:  font-family: inherit;   input:focus;   button con cursor: pointer y :hover
Caja:         contenido > relleno (padding) > borde (border) > margen (margin)
Tamaño:       content-box: width + relleno + borde  |  border-box: width ya los incluye
Márgenes:     margin: 0 auto centra una caja con width  |  los verticales se solapan
Mostrar:      block, inline, inline-block  |  none quita el hueco, visibility: hidden lo deja
Desbordar:    overflow: visible, hidden, scroll, auto
```

# Anexo C. Autoevaluación

## Preguntas cortas

1. ¿Qué ventaja tiene separar el contenido de la presentación?
2. Escribe la etiqueta que enlaza el archivo `css/estilos.css` y di dónde va.
3. ¿Qué diferencia hay entre una clase y un id? ¿Cuál puede repetirse?
4. ¿Por qué un `div` con borde no pone borde a los párrafos que tiene dentro?
5. Escribe `#ff6347` con `rgb()` y explica qué hace el cuarto número de `rgba()`.
6. ¿Qué diferencia hay entre `em` y `rem` en `font-size`? ¿Cuál se acumula?
7. ¿Por qué una fuente de Google Fonts se ve en cualquier ordenador y una que solo tienes instalada en el tuyo, no?
8. ¿Qué pasa si escribes `border-width` y `border-color` pero no `border-style`?
9. Nombra las cuatro capas del modelo de caja, de dentro hacia fuera.
10. ¿Qué diferencia hay entre `visibility: hidden` y `display: none`?

## Tipo test

1. ¿Qué selector afecta solo a los párrafos con la clase `aviso`?
    - a) `p .aviso`
    - b) `p.aviso`
    - c) `p, .aviso`
    - d) `#aviso p`
2. ¿Cuál es el selector más específico?
    - a) `article p`
    - b) `.videojuego p`
    - c) `#astro p`
    - d) `p`
3. Dos reglas con el mismo selector dan colores distintos al mismo elemento. ¿Cuál gana?
    - a) La primera
    - b) La que tenga más declaraciones
    - c) La que aparece después
    - d) Ninguna: sale negro
4. Un `div` tiene `font-size: 20px` y su párrafo, `font-size: 1.5em`. ¿Cuánto mide la letra del párrafo?
    - a) 15 px
    - b) 24 px
    - c) 30 px
    - d) 36 px
5. ¿Qué orden de reglas deja ver todos los estados de un enlace?
    - a) `:hover`, `:link`, `:visited`, `:active`
    - b) `:link`, `:visited`, `:hover`, `:active`
    - c) `:active`, `:hover`, `:visited`, `:link`
    - d) Da igual el orden
6. La hoja está en `css/estilos.css` y la imagen en `img/granos.png`. ¿Qué ruta va en `url()`?
    - a) `"img/granos.png"`
    - b) `"../img/granos.png"`
    - c) `"/css/img/granos.png"`
    - d) `"granos.png"`
7. Con `box-sizing: content-box`, ¿cuánto ocupa en horizontal una caja con `width: 250px; padding: 15px; border: 5px solid;`?
    - a) 250 px
    - b) 270 px
    - c) 290 px
    - d) 300 px
8. ¿Cómo se centra horizontalmente una caja de ancho fijo?
    - a) `text-align: center` en la caja
    - b) `margin: 0 auto`
    - c) `padding: auto`
    - d) `display: center`
9. Un `span` con `display: inline` tiene `width: 120px`. ¿Qué pasa con el ancho?
    - a) Mide 120 px
    - b) Mide 120 px más el relleno
    - c) Se ignora: mide lo que ocupe su texto
    - d) Pasa a ocupar toda la línea

## Razona

1. Marta tiene esta hoja y no entiende por qué el título de Astro Bot no sale rojo. ¿Qué le explicas y cómo lo arreglarías sin usar `!important`?

```css
#ganadores h3 { color: purple; }
.rojo { color: red; }   /* el h3 de Astro Bot tiene class="rojo" */
```

2. Escribes esta hoja y, al pasar el ratón por un enlace, no se pone naranja. ¿Por qué? ¿Cómo lo arreglas?

```css
a:hover { color: orange; }
a:link  { color: teal; }
```

3. Lucía quiere dos tarjetas de 300 px de ancho en total, con 20 px de relleno y 5 px de borde. Escribe `width: 300px` y en F12 le salen 350 px. ¿Por qué? Dale dos formas de arreglarlo.
