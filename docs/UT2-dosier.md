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

<!-- Notas del profesor: bloque 1 a partir de «1. Introducción a CSS» (diapositivas «UT2. Presentación: Introducción a CSS») y del ejercicio «UT2. Ejercicio 1: Selectores». Los siguientes bloques se añaden cuando se den. -->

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

Al terminar este bloque deberías ser capaz de:

- **Explicar** por qué se separa el contenido (HTML) de la presentación (CSS).
- **Escribir** reglas CSS con su selector y sus declaraciones, y comentarlas.
- **Enlazar** una hoja de estilos externa con `link` y saber cuándo usar las otras dos formas.
- **Elegir** el selector justo: etiqueta, clase, id, descendiente o agrupación.
- **Predecir** qué regla gana cuando varias afectan al mismo elemento: herencia, especificidad y orden.

## Índice

| | Bloque |
|---|---|
| [1](#bloque-1-introduccion-a-css) | Introducción a CSS |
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

# Anexo B. Mapa resumen

```text
Regla:      selector { propiedad: valor; propiedad: valor; }
Dónde:      archivo .css + <link rel="stylesheet" href="...">   (lo normal)
            <style> en el head  |  atributo style                (casi nunca)
Selectores: p  .clase  p.clase  #id  section p  h1, h2
Quién gana: 1. lo que selecciona el elemento > lo heredado
            2. más específico: ids > clases > etiquetas
            3. si empatan, el que aparece después
```

# Anexo C. Autoevaluación

## Preguntas cortas

1. ¿Qué ventaja tiene separar el contenido de la presentación?
2. Escribe la etiqueta que enlaza el archivo `css/estilos.css` y di dónde va.
3. ¿Qué diferencia hay entre una clase y un id? ¿Cuál puede repetirse?
4. ¿Por qué un `div` con borde no pone borde a los párrafos que tiene dentro?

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

## Razona

1. Marta tiene esta hoja y no entiende por qué el título de Astro Bot no sale rojo. ¿Qué le explicas y cómo lo arreglarías sin usar `!important`?

```css
#ganadores h3 { color: purple; }
.rojo { color: red; }   /* el h3 de Astro Bot tiene class="rojo" */
```
