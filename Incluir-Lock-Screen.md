La pantalla de lock screen es una funcionalidad que muestra un modal por encima de toda la aplicación cuando no se ha detectado actividad por parte del usuario durante el tiempo de vida que tiene su sesión en Laravel, su principal objetivo es avisar al usuario que su sesión ha caducado y que necesita identificarse nuevamente sin enviarlo directamente a la pantalla de login.

El modal permite a todo usuario ingresar su contraseña para activar nuevamente la sesión y no perder el trabajo en progreso.

# Como incorporar el lock screen a una plantilla base

1-. Incluir la sub-vista lock screen

Incluir la sub-vista **views/layouts/_lockscreen.blade.php** de preferencia al final del body, antes de la sección donde se carguen los archivos JavaScript, de una plantilla base.

    <!DOCTYPE html>
    <html lang="es_MX">
        <head> ... </head>
        <body>
            <!-- Marcado de la plantilla base -->
            ....
            <!-- Lock Screen -->
            @include('layouts._lockscreen')

            <!-- Archivos JS -->
            ....
        </body>
    </html>

2.- Agregar el archivo de estilo

Agregar a la plantilla base el archivo CSS del lock screen ubicado en **public/css/lockscreen.css**

    ...
    <head>
        ...
        <!-- CSS del  Lock Screen -->
        {{ HTML::style('css/lockscreen.css') }} 
    </head>
    ...

3.- Agregar el JS

Agregar a la plantilla base el archivo JS del lock screen ubicado en public/js/lockscreen.js.****

    ...
    <!-- JS del Lock Screen -->
    {{ HTML::script('js/lockscreen.js') }}
    ...

Es recomendable agregar este archivo al final del body con los demás archivos JS