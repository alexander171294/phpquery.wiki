# Indice

**PHP Devs**

* [Agregar variable](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#agregar-variable-a-vista)
* [Mostrar una vista](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#mostrar-una-vista)
* [Configuración](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#configuraci%C3%B3n) - [Parametros](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#par%C3%A1metros) - [Ejemplo](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#ejemplo-de-configuraci%C3%B3n)

**Web designers**

* [Mostrar variable](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#mostrar-variable)
* [Mostrar constante](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#constantes)
* [Globales](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#globales)
* [URL/URL FULL](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#url--urlfull)
* [Dumpear variable](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#var_dump-dump)
* [Utilizar IF](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#if-en-la-vista)
* [Utilizar FOR o LOOP](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#loop)

**Caché**

* [Develop activado](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#develop-activado)
* [Develop desactivado](https://github.com/alexander171294/phpquery/wiki/Ref%23View%5BES%5D#develop-desactivado)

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

## Mostrar variable

### Explicación

Puede utilizar {$nombre} para mostrar una variable previamente asignada en el controlador.

Se aceptan también arreglos o clases: {$nombre->propiedad} {$nombre['indice']} {$nombre[1]}

### Ejemplo

`<h1>{$titulo}</h1>`

## Constantes

### Explicación

De la misma forma que las variables, las constantes pueden ser mostradas {#constante#} tenga en cuenta que no se aceptan constantes objetos ni arreglos.
Puede definir las constantes con define('constante', 'valor');

### Ejemplo

`<script>var key = {#API_FACEBOOK#};</script>`

## Globales

### Explicación

Las variables globales son almacenadas en forma de arreglo dentro de _::$globals (una propiedad estática de la clase core) pueden ser almacenadas por el código en un controlador, pero el objetivo es guardar variables del framework como por ejemplo el controlador actual para poder ser utilizado en la vista.

Por el momento solo existen dos variables globales que son el archivo controlador y el controlador que se está ejecutando y que llama a la vista en el momento de su aparición, fileController y controller.

Puede ser utilizada de la siguiente forma: {%variableGlobal%}

### Ejemplo

`<title>Usted esta viendo {%controller%} definido en el archivo {%fileController%}</title>`

## URL / URL:FULL

### Explicación

URL Está diseñado para obtener el enlace actualmente abierto (http://ejemplo.com) pero solo hasta el dominio.

URL:FULL Está diseñado para obtener el enlace actualmente abierto pero completo (http://ejemplo.com/1/ver.html)

### Ejemplos

`{url}`

`{url:full}`

## Var_dump (DUMP)

### Explicación

Esto puede ser muy útil a la hora de debuguear pues lo que hace es ejecutar var_dump sobre una variable y mostrar el tipo de dato y el contenido de la misma.

### Ejemplo

{dump=$variable}

{dump=$variable->propiedad}

## If en la vista

### Explicación

Puede utilizar una estructura if en la vista con las siguientes etiquetas: {if=""} {else} {/if} donde else es opcional se acepta todo tipo de comparación.

### Ejemplo

`{if="($variable == $otra->propiedad) && CONSTANTE"} SE CUMPLE {else} NO SE CUMPLE {/if}`

## Loop

### Explicación

Esto es el equivalente al foreach de php y tiene la siguiente estructura:

{loop=$variables as $variable_individual}

{loop=$variables as $key to $variable_individual}

donde la primer variables ($variables) es el arreglo asociativo (o no) de valores que será puesto en $variable_individual

en el segundo ejemplo se agrega $key que es el indice o indice asociaciativo del arreglo.

Ambas variables ¿ pueden ser utilizadas luego dentro del bucle (y solo dentro del mismo).

la primer variable ($variables) se puede utilizar ->propiedad \['indice'\] (no es multidimensional solo es válido para la primera dimensión o propiedad) pero en $key y $variable_individual no se puede utilizar arreglos ni objetos.

### Ejemplo

`Seleccione categoria <select>{loop=$categorias as $id to $categoria} <option value="{$id}">{$categoria}</option> {/loop}</select>`

Para más información vea la guía de introducción a PHPQuery.

# Cache

## Develop activado

Si el modo desarrollador está activado, la clase gestora de plantillas genera un caché siempre (es decir con cada ejecución uno diferente) para evitar tener problemas a la hora de depurar el código, estos caché son almacenados donde se especifica en la configuración que por defecto es PHPQuery/cache

## Develop desactivado

Cuando el modo desarrollador está desactivado, la clase gestora de plantillas genera un solo caché, (salvo que no exista y en ese caso genera otro cache nuevo para reemplazar el inexistente) y nunca más vuelve a cachear para evitar consumir recursos. Si usted realiza una modificacion con este modo activado, tiene dos alternativas, borrar el caché desde la carpeta, o activar el modo desarrollador y refrezcar la página para que actualice el caché.
