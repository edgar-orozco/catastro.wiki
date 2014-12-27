El layout default o plantilla principal, o "master page" como suele conocerse en algunos frameworks es la base de la presentación de los elementos comunes del sistema. 

En esta plantilla se cargan los CSS principales del framework bootstrap, los CSS comunes de la aplicación y los js principales jQuery y angular que se pueden requerir en todas las vistas del sistema.

Se encuentra en el path: [app/views/layouts/default.blade.php](https://github.com/edgar-orozco/catastro/blob/staging/app/views/layouts/default.blade.php) Se compone de las siguientes secciones sustituíbles por cada plantilla que extienda su contenido:

* Sección **title**: Presenta el título de la página, su contenido es parte del tag head de nuestro HTML
* Sección **styles**: Es una sección para presentar estilo embedido en tags style dentro del head
* Sección **title_section**: Es un título de sección que se presenta en el header de la página.
* Sección **subtitle_section**: Es un subtítulo que se presenta inmediatamente después del título con un font más pequeño y más tenue.
* Sección **menú**: Es la sección de menú que se puede sobreescribir o se puede construir mediante una plantilla de forma automáticamente, se explica a detalle más adelante.
* Seccion **angular**: Esta sección sirve para inicializar valores de aplicación angularJS en caso de requerirse
* Sección **breadcrumbs**: En esta sección pueden sustituirse valores de breadcrumbs o guía de posición en el sistema.
* Sección **content**: Es la sección principal del contenido de nuestra página.
* Sección **javascript**: Esta sección se carga al final de todos los elementos y sirve para escribir código JS desde las plantillas que extienden el layout principal.
