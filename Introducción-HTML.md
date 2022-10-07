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
| `<p>`           |  Parrafo |         `<p>` |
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