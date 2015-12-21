# Referencias de clase View para desarrolladores PHP:

## Agregar variable a vista
Para agregar una variable a la vista usted puede utilizar la función assign(string $name, multiple $data); donde el segundo parámetro no necesariamente debe ser un string.

`_::$view->assign('ejemplo', 'mi valor');`

## Mostrar una vista
Para mostrar un archivo específico usted puede utilizar la función show(string $fileName); donde filename es el nombre del archivo a cargar, y su extensión está dada por la clase de configuración. (ver más adelante)

`_::$view->show('ejemplo');`

## Configuración
En el archivo index, o cualquier archivo de configuración que usted desee cargar antes que ejecutar la vista dado por la siguiente linea:

`_::$view->execute();`

Usted puede alterar la configuración del gestor de plantillas usando la clase estática diseñada para tal objeto (tenga en cuenta que también puede hacerlo en un controlador específico, pero esto afecta a todas las demás ejecuciones de la misma llamada)

### Parámetros

`$folder (default = __DIR__.'/views/')`

`$cache (default = true)`

`$extension (default = '.tpl')`

`$cacheDir (default = __DIR__.'/phpQuery/cache/')`

### Explicacion de parametros

$folder establece la ubicación de las vistas
$cache establece si se utilizará o no caché permanente (en caso de ser falso se recacheará en todo momento)
$extension establece la extensión de las vistas, puede ponerlo a gusto.
$cacheDir establece la ubicación donde se guardará el caché.

### Ejemplo de configuración

En index.php para cambiar la extensión de las vistas usted podría utilizar:

`tplData::$extension = '.html';`

# Referencias de clase View para diseñadores web: