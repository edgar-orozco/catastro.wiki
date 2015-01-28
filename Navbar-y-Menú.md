El navbar del menú base se encuentra en la [plantilla principal](https://github.com/edgar-orozco/catastro/blob/staging/app/views/layouts/default.blade.php). Los elementos comunes son:

* Nombre del sistema
* Liga al "home"
* Liga para mostrar y editar datos de usuario (Perfil de usuario y cambio de password)
* Botón para salir del sistema.

Pueden agregarse más elementos a la barra de menú de forma automática creando una plantilla con el nombre: menu.blade.php dentro del directorio en el que estemos trabajando.

**Ejemplo:**

Supongamos que requerimos meter un menú de dos niveles con la etiqueta principal "Línea de captura" y dentro de este menú los elementos "Pago de derechos" y "Pago de adeudo" que sean accesibles sólo al rol "Administrador" o a los usuarios que tengan el permiso para "crear_linea_captura".

Para ello realizamos los siguientes pasos:
1. Creamos el permiso "crear_linea_captura" desde el administrador de permisos.

2. Asociamos el permiso al rol "Administrador" desde el administrador de roles.

3. Creamos un directorio "lineacaptura" en el directorio "views"

4. Creamos una plantilla menu.blade.php con una lista html y validación de rol y permiso dentro del mismo de la siguiente forma:
```php
@if(!Auth::guest() && ( Auth::user()->hasRole("Administrador") || Auth::user()->can("crear_linea_captura")))
    
     <li class="dropdown @if(Request::is('lineacaptura/*')) active @endif">
        
        <a data-toggle="dropdown" class="dropdown-toggle" href="#">
            Línea de captura 
            <b class="caret"></b>
        </a>
        
        <ul role="menu" class="dropdown-menu">

            <li class="@if(Request::is('lineacaptura/pago')) active @endif">
                <a href="{{URL::to('lineacaptura/pago)}}">
                    <i class="glyphicon glyphicon-user"></i>&nbsp;
                    Pago de derechos
                </a>
            </li>
            
            <li class="@if(Request::is('lineacaptura/adeudo')) active @endif">
                <a href="{{URL::to('admin/permission')}}">
                    <i class="glyphicon glyphicon-lock"></i>&nbsp;
                    Pago de adeudo
                </a>
            </li>
            
        </ul>
        
    </li>
@endif
```
5. Cerrar sesión y loguearse nuevamente en el sistema con el rol que pueda ver el permiso. **Es importante abrir y cerrar sesión puesto que el menú se guarda en sesión de inicio, por lo que un nuevo menú no será visible si no se regenera la sesión inicial.**

6. De requerirse una estructura con mayor anidación, iconos, u otro tipo de controles como input de búsqueda puede agregarse siguiendo las reglas de markup y clases de [Bootstrap 3](http://getbootstrap.com/components/#navbar)