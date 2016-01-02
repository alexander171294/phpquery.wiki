# indice

# objectVar

## Constructor

## Métodos de casteado

### Introducción
### real()
### entities()
### noParseBR()
### parseBBC()
### upper()
### lower()

## Métodos de utilidad

### Introducción
### seo()
### md5()
### hash()
### b64_e()
### b64_d()
### urlencode()
### urldecode()

## Funciones con retorno

### Introducción
### int()
### len()
### isEmail()
### check($theHash)

## Funciones de busqueda, filtrado y REGEX

### Introducción
### find

### filter

Cuenta con 3 parámetros: $match, $type = FILTER_DELETE, $value = null

Y fué diseñada para eliminar o reemplazar partes del valor del objeto.

La función Filter funciona diferente dependiendo del parámetro Type, que puede ser de los siguientes valores:

**FILTER_DELETE**

Eliminar o reemplazar por $value, el valor de $match en la cadena. 

**FILTER_TO_EOL**

Filter to End Of Line, elimina desde $match hasta el final del valor del objeto

**FILTER_TO_SOL**

Filter to Start Of Line, elimina desde $match hasta el inicio del valor del objeto

**USE_REGEX**

Similar a FILTER_DELETE, pero match puede ser una expresión regular.

**Ejemplos:**

`$var = new ObjectVar('Cadena de ejemplo para demostrar la funcion')`

`$var->filter('ejemplo')`

`echo $var;`

Resultado: _cadena de para demostrar la funcion_

`$var->filter('ejemplo', FILTER_DELETE, '[Contenido Editado]')`

`echo $var;`

Resultado: _cadena de [Contenido Editado] para demostrar la funcion_

`$var->filter('ejemplo', TO_EOL)`

`echo $var;`

Resultado: _cadena de_

`$var->filter('ejemplo', TO_SOL)`

`echo $var;`

Resultado: _para demostrar la funcion_

`$var->filter('/([d]*)/', USE_REGEX)`

`echo $var;`

Resultado: _caena e ejemplo para emostrar la funcion_

`$var->filter('/([d]*)/', USE_REGEX, 'sp$1')`

`echo $var;`

Resultado: _caspdena spde ejemplo para spdemostrar la funcion_

# postVar getVar requestVar

## Introducción

Las clases postVar getVar requestVar cuentan con las mismas funciones que objectVar, la diferencia es que en objectVar uno asigna valores a la clase, y en post,get,requestVar uno asigna un índice para obtener el valor desde las SUPER GLOALES correspondientes.

## Constructores

`$var = new postVar('ejemplo');`

es lo mismo que:

`$var = new objectVar($_POST['ejemplo']);`

***

`$var = new getVar('ejemplo');`

es lo mismo que:

`$var = new objectVar($_GET['ejemplo']);`

***

`$var = new requestVar('ejemplo');`

es lo mismo que:

`$var = new objectVar($_REQUEST['ejemplo']);`

# sessionVar

## Introducción

Los objetos de sessión soportan todas las funciones y métodos de objectVar

## Crear variable de sesion

`$obj = new sessionVar('index');`

Similar en php nativo: (Vea variable por referencia)

`$var = &$_SESSION['index'];`

## Establecer valores

`$obj->set('valor');`

Equivalente en php nativo a:

`$_SESSION['index'] = 'valor';`

## Eliminar variable

`$obj->destroy();`

Equivalente en php nativo a:

`unset($_SESSION['index']);`

# cookieVar

## Crear cookie

En caso de existir automáticamente adquiere el valor de la cookie.

$cookie = new cookieVar('nombre de cookie');

En caso de no existir la cookie se crea vacía.

## Setear un nuevo valor

Tanto para cookies existentes o no existentes:

$cookie->set('Nuevo valor de cookie', $lifetime);

Para ver como funciona la clase _date por favor leer la referencia correspondiente, lifetime debe ser una instancia de _date.

## Eliminar cookie

Esto envía una solicitud al navegador para borrar la cookie.

$cookie->destroy();