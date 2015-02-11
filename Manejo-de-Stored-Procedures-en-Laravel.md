Laravel no tiene alguna herramienta nativa para el manejo de stored procedures como tal.
Sin embargo cuenta con métodos para poder acceder al layer de abstracción de base de datos de PHP PDO para poder ejecutar cualquier procedimiento directamente como lo haríamos desde PHP.

Para poder aprovechar las bondades de los Stored Procedures (en adelante llamados SP) nos valdremos de dos herramientas que provee Laravel:

[Migrations](http://laravel.com/docs/4.2/migrations)

Migrations lo usaremos para poder versionar nuestros cambios al código de los SP y poder compartir esos cambios con todo el equipo de trajo, de esta forma la base de datos de todo el equipo de trabajo estará en las mismas condiciones de poder ejecutar la última versión de nuestro SP.

Procederemos de la siguiente manera:

1.- Crear un migration para nuestro SP

`php artisan generate:migration create_mistoredproc_function`

Este comando genera un archivo dentro de la estructura del proyecto en ***app/database/migrations***

Dentro de los métodos ***up()*** y ***down()*** que se generaron podemos construir lo siguiente:

```php
	public function up()
	{
            $sql = <<<FinSP
    CREATE OR REPLACE FUNCTION mifuncion()
     ......
     ......
    END;
    $$ LANGUAGE plpgsql;
FinSP;
            DB::connection()->getPdo()->exec($sql);
	}
	/**
	 * Reverse the migrations.
	 *
	 * @return void
	 */
	public function down()
	{
            $sql = "DROP FUNCTION IF EXISTS mifuncion();";
            DB::connection()->getPdo()->exec($sql);
	}
```

2.- Se debe ejecutar la migración para generar el SP

```
php artisan migrate
```

3.- Para usar la función creada en la BD podemos proceder con los raw expressions de Laravel de la siguiente forma:

```php
DB::select('SELECT mifuncion()');`
```

Si la función acepta parámetros entonces podemos ejecutar con paso de parametros como sigue:
```php
DB::select('SELECT mifuncion(?, ?, ?)', array($param1, $param2, $param3) );
```
Un ejemplo completo y funcional de la creación de SP con migrations puede tomarse de la [función para el cálculo del impuesto predial](https://github.com/edgar-orozco/catastro/blob/staging/app/database/migrations/2014_10_29_140446_create_impuesto_predial_function.php)
 
Para ejecutar la función de ejemplo desde tinker hacemos:

    [vagrant@catastro-dev html]$ php artisan tinker

```php
     [1] > $res = DB::select("select impuesto_predial('U', 500000, 2014, 1)");

     // array(
     //   0 => object(stdClass)(
     //     'impuesto_predial' => '939.9890000000000000'
     //   )
     // )
```
