La web está construida usando el servicio github pages, que lo que hace es ejecutar el sistema [Jekyll](http://jekyllrb.com) para construir la web. Por lo tanto, en general, se puede usar como referencia la [documentación de Jekyll](http://jekyllrb.com/docs/home/).

Si simplemente quieres añadir o editar contenido de la web, no es necesario entrar en mucho detalle.
Básicamente se reduce a lo siguiente:

### Cómo editar/subir/borrar archivos en github.

A un nivel básico, es bastante simple. Simplemente tienes que iniciar sesión desde el github de lewis o desde otra cuenta autorizada y entrar en [el repositorio de la web](https://github.com/lewiscarroll/lewiscarroll.github.io). Desde ahi podrás navegar a través de la estructura de archivos de la web. Una vez hayas seleccionado un archivo, verás unos simbolitos para editar (lápiz) / eliminar (papelera) el archivo en cuestión.
Una vez editado, en la parte inferior de la página, donde pone _Commit changes_ introduce una breve descripción del cambio que has hecho. Para guardar los cambios dale al botón verde que pone _Commit changes_.

### Qué archivos editar/crear para modificar el contenido.
Básicamente existen dos tipos de contenido, los **posts** y las **páginas**.
- Los posts están en la carpeta `_posts`. Si añades un archivo nuevo (debe tener el debido nombre de archivo para que el sistema lo reconozca) en dicha carpeta, el sistema añadirá automaticamente el post a la página.
- Las páginas están sueltas en el directorio principal de la web.
Todo archivo, tanto las páginas como los posts, tiene una cabecera donde va la información de la publicación. Es importante rellenar esta cabecera para evitar posibles errores...

[Aquí](https://github.com/lewiscarroll/lewiscarroll.github.io/wiki/Estructura-de-los-archivos) he puesto más detalladamente la información sobre como se estructuran los archivos de posts y páginas.