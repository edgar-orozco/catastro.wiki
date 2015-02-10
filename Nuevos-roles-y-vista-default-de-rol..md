Cuando se genera un nuevo rol y se requiere usar los menús y layout default, es necesario implementar una plantilla que extienda la plantilla default y debe de configurarse en el método showWelcome del HomeController.

Pej. Se requiere el nuevo rol "Jefe de cartografía" e implementar su landpage default con las mismas propiedades de la layout default.

1. Se da de alta el rol en el administrador de roles y se asocian sus permisos correspondientes.
1. Se crea una plantilla en el directorio app/views/jefe-cartografia.blade.php (ver plantilla de [superusuario.blade.php](https://github.com/edgar-orozco/catastro/blob/staging/app/views/superusuario.blade.php))
1. Se agrega la nueva plantilla y rol al método showWelcome del HomeController (ver detalle del rol superusuario en [HomeController](https://github.com/edgar-orozco/catastro/blob/staging/app/controllers/HomeController.php#L26-L28))


