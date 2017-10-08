Cada post/archivo de la web está asociado a un archivo. Las páginas se guardan en el directorio principal y los posts en el directorio `_posts`. Para que el sistema reconozca los formatos, los archivos deben tener la extensión `.md`.

Es importante tener en cuenta 3 detalles a la hora de crear/editar estos archivos:
- El nombre del archivo
- La cabecera
- El contenido del archivo

## Nombre del archivo
Los nombres no deben contener espacios, en lugar de ellos usaremos guiones `-`.  
Además, en el caso de los _posts_, tenemos que seguir el siguiente formato:  
`año-mes-día-nombre-del-post.md`, por ejemplo `2017-09-25-jam-session.md`

## Cabecera
Cada post/página **debe** empezar con una cabecera. En la cabecera va la información básica sobre el archivo.
La cabecera está delimitada por tres guiones `---` (tanto al inicio como al final). Para que la página reconozca el tipo de archivo debemos especificar un `layout`, que en el caso de los posts debe ser igual a `post`y de las páginas `page`. También es necesario especificar el título de la página/post, de la siguiente manera `title: "Nombre de la pagina"` (acuerdate de poner las comillas `"` al rededor del título). Además, en las páginas, es necesario incluir el parámetro `permalink`, que indicará cual debe ser la url de la página.
- Ejemplo de cabecera de post:
> `---`  
> `layout: post`  
> `title: "Jam Session"`  
> `---` 

- Ejemplo de cabecera de página:
> `---`  
> `layout: page`  
> `title: "Fotografía y revelado"`  
> `permalink: /fotografía-y-revelado/`  
> `---`  

## Contenido

Debajo de la cabezera ya puedes introducir el contenido. Acuerdate de respetar la [Guía de estilos](https://github.com/lewiscarroll/lewiscarroll.github.io/wiki/Gu%C3%ADa-de-estilos).  

Un detalle interesante: a veces el contenido de un post puede ser muy largo y puede resultar molesto que se vea todo su contenido en la página principal de la web. Si quieres introducir un link de _Sigue leyendo_, introduce entre el contenido del post (en el sitio donde quieras que se interrumpa el post) el siguiente código: `<!-- more -->`  

[Ejemplo de código de post](https://raw.githubusercontent.com/lewiscarroll/lewiscarroll.github.io/master/_posts/2017-10-07-Festival-de-jazz-de-madrid-2017.md)