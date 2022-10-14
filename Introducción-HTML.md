# Introducción HTML

HTML es el lenguaje de marcado estándar para crear páginas Web.

***

## ¿Qué es HTML?

* HTML significa Hyper Text Markup Language (Lenguaje de marcado de hipertexto)
* HTML es el lenguaje de marcado estándar para crear páginas Web
* HTML describe la estructura de una página Web
* HTML consta de una serie de elementos
* Los elementos HTML indican al navegador cómo mostrar el contenido
* Los elementos HTML etiquetan piezas de contenido como "esto es un encabezado", "esto es un párrafo", "esto es un enlace", etc.

```
<!DOCTYPE html>
<html>
  <head>
    <title>Mi Pagina</title>
  </head>
  <body>

    <h1>Titulo de un articulo</h1>
    <p>Contenido del articulo</p>

  </body>
</html>
```

#### Explicación del código

* La declaración define que este documento es un documento HTML5 `<!DOCTYPE html>`
* El elemento es el elemento raíz de una página HTML `<html>`
* El elemento contiene metainformación sobre la página HTML `<head>`
* El elemento especifica un título para la página HTML (que se muestra en la barra de título del navegador o en la pestaña de la página) `<title>`
* El elemento define el cuerpo del documento, y es un contenedor para todos los contenidos visibles, como encabezados, párrafos, imágenes, hipervínculos, tablas, listas, etc. `<body>`
* El elemento define un encabezado grande `<h1>`
* El elemento define un párrafo `<p>`

***
# Elementos HTML

Un elemento HTML se define mediante una etiqueta de inicio, algo de contenido y una etiqueta de fin.

```
<tagname> El contenido va aquí... </tagname>
```

| Tag de apertura | Contenido| Tag de cierre |
|-----------------|:--------:|--------------:|
| `<h1>`          |  Titulo  |       `</h1>` |
| `<p>`           |  Parrafo |         `</p>` |
| `<br>`          |   Nada   |          Nada |

> **Nota:** Algunos elementos HTML no tienen contenido (como el elemento `<br>`). Estos elementos se denominan elementos vacíos. ¡Los elementos vacíos no tienen una etiqueta final!

## HTML anidado

Los elementos HTML se pueden anidar (esto significa que los elementos pueden contener otros elementos).

Todos los documentos HTML constan de elementos HTML anidados.

## Etiqueta final

Algunos elementos HTML se mostrarán correctamente, incluso si olvida la etiqueta final, sin embargo, ¡nunca confíes en esto! ¡Pueden producirse resultados y errores inesperados si olvida la etiqueta final!

```
<p> Párrafo número 1
<p> Párrafo número 2
```

## Elementos Vacíos

Los elementos HTML sin contenido se denominan elementos vacíos.

La etiqueta `<br>` define un salto de línea y es un elemento vacío sin una etiqueta de cierre: 

```
<p>Este es un <br> párrafo con salto de línea.</p>
```

## No se distinguen las mayusculas de minusculas

HTML no distinge enre `<H1>` y `<h1>`


***

## Ejemplos básicos de HTML

En esta sección se mostrarán algunos ejemplos básicos de HTML y algunas de las etiquetas más usadas.

Para esta sección es importante que tomes en cuenta que no importa si no conoces las etiquetas aun, estas las veremos a detalle más adelante.

### Encabezados

Los encabezados en HTML se definen con las etiquetas que van de `<h1>` hasta la `<h6>`.

En esta lógica `<h1>` representa el título más grande, y `<h6>` el más pequeño.

```
<h1>Título 1</h1>
<h2>Título 2</h2>
<h3>Títlulo 3</h3>
```

### Párrafos

Los párrafos HTML se definen con la etiqueta `<p>`

```
<p>Parrafo numero 1</p>
<p>Parrafo numero 2</p>
```

### Enlaces

Los enlaces en HTML se son representados por la etiqueta `<a>`.

En esta etiqueta el link del vínculo se especifica en el atributo `href`. No te preocupes por no entender ahora mismo que es un atributo, lo veremos en detalle más adelante. Por ahora solo debemos entender, que estos permiten proporcionar información adicional a los elementos.

```
<a href="https://github.com/NAP6/Curso-Desarrollo-Web">Curso de desarrollo web</a>
```

### Imágenes

Las imagenes en Html se definen con la etiqueta `<img>` y sus atributos más importantes:

- **src:** El origen del archivo.
- **alt:** El texto alternativo, en caso de no poder cargar la imagen.
- **width:** El ancho de la imagen.
- **height:** El alto de la imagen.

```
<img src="imagen.jpg" alt="Mi Imagen" width="104" height="142">
```

### Texto Importante

El texto con una fuerte importancia se define con la etiqueta `<strong>`, y su contenido es típicamente desplegado en negrita.

```
<p>En este texto lo <strong>importante</strong> es que se entienda</p>
```

### Tablas

Este es un elemento HTML un tanto más complejo que los anteriores, y lo veremos más a profundidad en el futuro. Pero para que seas capaz de empezar a utilizarlo veremos sus componentes basicos.

Una tabla en html esta compuesta por 3 etiquetas básicas:
- `<table>`: que define la tabla.
- `<tr>`: Que define una fila.
- `<td>`: Que define una celda de la tabla.

A continuanción podemos ver un ejemplo:

```
<table>
  <tr>
    <th>ID</th>
    <th>Nombre</th>
    <th>Teléfono</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Maria</td>
    <td>0987457621</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Francisco</td>
    <td>0986354729</td>
  </tr>
</table>
```