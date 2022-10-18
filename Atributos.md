# Atributos HTML

Los atributos HTML proporcionan información adicional sobre los elementos HTML.

## Atributos HTML

* Todos los elementos HTML pueden tener **atributos**
* Los atributos proporcionan **información adicional** sobre los elementos .
* Los atributos siempre se especifican en la **etiqueta de inicio**
* Los atributos generalmente vienen en pares de nombre/valor como: **nombre="valor"**

## El atributo href

La `<a>` etiqueta define un hipervínculo. El hrefatributo especifica la URL de la página a la que va el enlace:

```
<a href="https://www.google.com">Visit W3Schools</a>
```

## El atributo src

La `<img>` etiqueta se utiliza para incrustar una imagen en una página HTML. El srcatributo especifica la ruta a la imagen que se va a mostrar:

## Los atributos de ancho y alto

La etiqueta `<img>` también debe contener los atributos `widthy` y `height` que especifican el ancho y el alto de la imagen (en píxeles):

```
<img src="imagen.jpg" width="500" height="600">
```

## El atributo alt

El atributo `alt` requerido para la etiqueta `<img>` especifica un texto alternativo para una imagen, si la imagen por algún motivo no se puede mostrar. Esto puede deberse a una conexión lenta, a un error en el atributo `src`, o si el usuario usa un lector de pantalla.

```
<img src="imagen.jpg" alt="Persona escalando">
```

## El atributo de estilo

El atributo `style` se usa para agregar estilos a un elemento, como color, fuente, tamaño y más.

```
<p style="color:red;">Parrafo rojo.</p>
```
# El atributo lang

Siempre debe incluir el atributo `lang` dentro de la etiqueta `<html>`, para declarar el idioma de la página web. Esto está destinado a ayudar a los motores de búsqueda y navegadores.

El siguiente ejemplo especifica el inglés como idioma:

```
<!DOCTYPE html>
<html lang="en">
<body>
...
</body>
</html>
```

Los códigos de países también se pueden agregar al código de idioma en el atributo `lang `. Entonces, los dos primeros caracteres definen el idioma de la página HTML y los dos últimos caracteres definen el país.

```
<!DOCTYPE html>
<html lang="en-US">
<body>
...
</body>
</html>
```
## El atributo del título

El atributo `title` define alguna información adicional sobre un elemento.

El valor del atributo de `title` se mostrará como información sobre herramientas cuando pase el mouse sobre el elemento:

```
<p title="Tooltip">Algun parrafo.</p>
```