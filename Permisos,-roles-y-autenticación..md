Los permisos a las funcionalidades del sistema se definen en la tabla "permissions" del sistema, o desde la interfaz de administración de permisos

Entrar como administrador o super usuario, navegar por el menú "Administrar" -> "Permisos"

Crear un permiso siguiendo la regla simple de sustituir espacios con guiones bajos, de tal forma que un permiso como "consultar datos de predial" debe quedar como "consultar_datos_de_predial" o simplemente "consultar_perdial", agregar una descripción de la acción que otorga el permiso y guardar.

Este permiso posteriormente puede agregarse a un rol y puede evaluarse directamente.

**Ejemplo**

Supongamos que se desea saber si un usuario tiene permiso para "consultar_predial" por lo que podemos hacer lo siguiente desde algún controlador o desde alguna plantilla blade:
```php
    if ( Auth::user()->can("consultar_predial") ) {
        //El usuario tiene permiso para consultar_predial.
    }
```
Para asignar el permiso a un rol se debe entrar como administrador o super usuario, modificar o crear un rol y seleccionar el permiso de la lista de permisos y oprimir el botón "Guardar"

Para saber si un usuario tiene determinado rol se puede hacer lo siguiente desde un controlador o desde una plantilla blade:
```php
    if ( Auth::user()->hasRole("Administrador") ) {
        //El usuario tiene el rol Administrador
    }
```
**Diagrama ER**

A continuación un diagrama que muestra las relaciones entre las entidades involucradas en los procesos de autenticación, roles y permisos.

[Diagrama ERD auth, roles y permisos.](https://drive.google.com/file/d/0B8oA5mJXNTfgdlM4V2tGTkI0RTQ/view?usp=sharing)
