# Indice

**Funciones**
* [init](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#init)
* [declare/define_controller](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#declaredefine_controller)
* [declare_model](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#declare_model)
* [declare_extra](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#declare_extra)
* [declare_component](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#declare_component)
* [define_autocall](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#define_autocall)
* [execute](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#execute)
* [attach_footer](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#attach_footer)
* [isPost](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#ispost)
* [factory](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#factory)
* [redirect](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#redirect)
* [cost](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#cost)

**Propiedades**
* [$db](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#db)
* [$view](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#view)
* [$models](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#models)
* [$session](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#session)
* [$post - $get - $request](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#post---get---request)
* [$cookie](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#cookie)
* [$globals](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#globals)
* [$isPost](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#ispost-1)

**Otros detalles**
* [obsoletos](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#obsoletos)

# Funciones

A continuación se especificarán los detalles de todas las funciones públicas disponibles a la última versión del framework (tenga en cuenta que aquellas [funciones obsoletas](https://github.com/alexander171294/phpquery/wiki/Ref%23Core%5BES%5D#obsoletos) se encuentran en la sección de otros detalles)

***

## init

### Objetivo

El objetivo de la función init es inicializar las configuraciones básicas y carga de componentes necesarios para el funcionamiento del framework, debe ser ejecutada previo a la declaración de controladores, definiciones de controladores y autocalls.

### Detalles

El parametro principal es un booleano correspondiente a la variable DevMode (modo desarrollador) en caso de estar seteado como verdadero, se activan los mensajes de errores, y los dumps de consumo.
Por defecto activado.

Si usted está programando por favor setee el parametro en verdadero, si usted ya finalizó el desarrollo y su aplicación está lista para publicarse por favor setee este valor en falso.

### Ejemplos

`_::init();`

`_::init(true);`

`_::init(false);`

***

## declare/define_controller

La referencia de las funciones define_controller y declare_controllers son propias del manejo de controladores y puede verlas en la [pagina de referncias de controladores](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D)

***

## declare_model

### Objetivos

Función diseñada para cargar los modelos necesarios para la ejecución del código, en la versión 1.0 RC-1 y todas las siguientes versiones se implementó la carga automática de estos modelos, cuando usted instancia un objeto de una clase inexistente se trata de cargar el modelo correspondiente.

### Detalles

Actualmente no es necesaria la utilización de esta función, es ejecutada automáticamente a la hora de cargar un modelo, de modo que usted no necesita llamar dicha función, de igual forma sigue existiendo porque el sistema de carga automática utiliza esta función para cargar aquellos modelos no cargados.

No obstante si usted desactiva el sistema de carga automática por cualquier conflicto necesitaría llamar a dicha función para cargar todos los modelos.

Si ejecuta la función antes de la carga automática, la carga automática para dicho modelo no se ejecutará.

### Ejemplos

`_::declare_model('nombreModelo');`

***

## declare_extra

### Objetivos

Carga un archivo de la carpeta extras evitando la carga multiple en caso de redirecciones y otros. El objetivo de estos archivos es incorporar funciones de uso común que no se deseen implementar como componente sino simples funciones propias para ayudar al desarrollo de un proyecto específico.

### Detalles

Permite por su parametro cargar archivos una sola vez por ejecución de la carpeta "extras" definida en coreData. Similar a require_once pero todos los archivos cargados son "logueados" para en un futuro crear una función que liste todas los archivos cargados y su motivo (para poder debuguear, analizar y optimizar los códigos)

### Ejemplos

`_::declare_extra('archivo');`

***

## declare_component

### Objetivos

La idea del framework es cargar librerías por demanda y no que estén siempre disponibles, de modo que las librerías que usted necesite utilizar debe declararlas antes de utilizarlas, esto incluirá el archivo en cuestión y dejará un registro.
Incluso el propio framework carga algunas partes de si mismo como componentes (y pueden ser reemplazados por otros, mecanismo conocido como Force_CDC). Esto reduce el impacto en los recursos disponibles y permite distribuir mucho mejor las cargas.

### Detalles

Si usted necesita utilizar una librería externa, por ejemplo una clase para enviar emails, puede poner la librería dentro de phpQuery/components/thirdparty y luego cargar el archivo con _::declare_component('nombreArchivo');

Por defecto hay algunas librerías que usted puede utilizar (por favor revisar el apartado de referencias de librerías de terceros).

### Ejemplos

`_::declare_component('curl');`

***

## define_autocall

### Objetivos

El objetivo de autocall era crear un "controlador" que sea ejecutado al mismo tiempo que se define, es decir una función que se ejecute siempre. Para lo cual se creó la función autocall, que define una funcion y ademas la ejecuta

### Detalles

**Si se define en el archivo index** (o similar momento de ejecución)

La función será ejecutada previo a cualquier controlador, y se ejecutará SIEMPRE.

**Si se define en el archivo de un controlador**

La función se ejecutará en la carga de cualquier controlador de ese archivo. Y antes de que se ejecute cualquier controlador.

**Si se define en un controlador**

La función definida dentro de un controlador será ejecutada en el momento que es definida (junto con el controlador) esta práctica **NO ES RECOMENDADA**, sugerimos crear una función en un archivo extra, cargarlo y llamar a dicha función, la autoejecución de una función en su declaración con el solo objetivo de particionar visualmente el código es una carga innecesaria.

La función define_autocall también incluye un segundo parametro booleano para dumpear el consumo de recursos de la misma (como el define_controller)

### Ejemplos

_::define_autocall(function(){ echo 'Hola mundo!'; });

***

## execute

### Objetivos

Execute es la función que efectúa la selección del controlador respondiente a la página actual, luego de ejecutar todos los autocall previos se ejecuta el controlador seleccionado en el parametro de execute, y luego todos las funciones attach_footer (ver detalles más adelante)

### Detalles

Es la función principal sin la misma no se ejecutaría ningún controlador.
Generalmente se pasa como parámetro una variable que tiene el nombre del controlador cargado (también podría verse como el nombre de la sección del sitio web a mostrar).

Generalmente posterior a la llamada de esta función se hace efectivo el muestreo de "vistas" es decir generar el resultado de los diseños con _::$view->execute();

### Ejemplos

`_::execute('ControllerName');`

***

`// then set the variable for select controller (in this case "action")`

`$action = isset($_GET['action']) ? $_GET['action'] : 'home';`

`// execute the action (that is, call controller set in $action if exist)`

`_::execute($action);`


***

## attach_footer

### Objetivos

La idea de attach_footer es crear un pseudo autocall pero que en vez de ejecutar las funciones instantaneamente después de su definición, la misma se ejecuta al finalizar la ejecución de todas las autocalls y el controlador correspondiente.

Attach_footer fué diseñado como contraparte de attach_header (función obsoleta que fué reemplazada por define_autocall) dado el hecho de que attach_header no corre más, probablemente esta función sea renombrada por define_autocall_end

### Detalles

Su primer parametro es una función que será ejecutada, puede ser anónima o el nombre de una función existente.
En teoría debería haber un segundo parámetro booleano para dumpear el consumo de la función pero la misma fué diseñada en la época de attach_header donde no se controlaba el consumo individual de las funciones, se prevee que para la versión 1.0-RC2 sea reemplazada por define_autocall_end y se agregue este parametro. No te contengas de utilizar esta función puesto que cuando se cree la nueva función la actual seguirá funcionando como alias dejando tus códigos plenamente funcionales.

### Ejemplos

`_::attach_footer(function(){ echo 'hola'; })`

***

## isPost

### Objetivos

Comprobar el envío de un formulario utilizando el metodo post (también funciona con ajax)

### Detalles

Esta función devuelve true si se ejecuta despues de lanzar un formulario como POST, o false al cargar como GET.

### Ejemplos

if(_::isPost()){ echo 'se envio un formulario'; } else { echo 'no se envio un formulario'; }

***

## factory

### Objetivos

Crear multiples objetos a partir de un arreglo con ids, genera un bucle que instancia objetos de una clase especificada pasandole como parametro el valor del indice específicado.
La idea es generar objetos a partir del resultado de un fetchAll() muy útil para ORM que genera objetos con el constructor de la clase (como el ORM por defecto)

### Detalles

_::factory(ARREGLO, INDICE, CLASE)

el arreglo: [0] => { INDICE: valor, OTRA-PROPIEDAD: valor }, [1] => { INDICE: valor, OTRA-PROPIEDAD: valor }

Genera objeto 0 utilizando el valor de indice para construir un objeto de la clase
$out[0] = new($in[INDICE]);
Genera objeto 1 con el mismo formato
$out[1] = new($in[INDICE]);
Devuelve todos los objetos.

### Ejemplos

`$objetos = _::factory(modelo::getAll(), 'Primary_Key', 'modelo');`

***

## redirect

### Objetivos

Redireccionar un controlador hacia otro, se puede hacer internamente pasando como parametro el controlador a cargar, la idea es que desde un controlador erroneo se pueda ejecutar el controlador correcto sin redireccion HTML, aunque tiene un parametro para lanzar un header con una redirección.

### Detalles

El primer parametro es el nombre del controlador a ser ejecutado, el segundo un boolean que establece si en vez de hacer una redirección hacia otro controlador se hace utilizando header location para redireccionar html.

Si usted utiliza true en el segundo parametro (por defecto true) se tratará de ejecutar otro controlador.

Si usted utiliza false en el segundo parámetro el primer parámetro debería ser una url (link) para redireccionar por http.

Hay que tener en cuenta que el primer redirect (hacia otro controlador) no frena la ejecución del controlador actual por lo que debería utilizar un return para evitar la continuidad de la ejecución del controlador actual.

### Ejemplos

`return _::redirect('otroControlador');`

`_::redirect('http://google.com', false);`

***

## Cost

### Set_time

Inicia el conteo de recursos a partir del momento en que es llamada, utiliza una Key para luego con get_cost obtener los recursos contados desde ese punto y no confundir con otras cuentas.

_::set_time('KEY');

Si se llama dos veces para la misma key, la segunda ejecución reinicia el conteo.

### get_cost

Obtiene los costos utilizando una key si no se setea parametro se refiere a los costos generales.

_::get_cost('KEY');

devuelve STRING formatted.

### saved_costs

Se comprueba si ya fué iniciada la cuenta de recursos para una key especifica

_::saved_costs('KEY'); 

Devuelve boolean.

# Propiedades

## $db

Contiene el resultado del componente ORM (si se hizo un force_CDC este parametro puede llegar a ser nulo, depende completamente de la función de la nueva librería cargada).

El actual orm devuelve una instancia de PDO que le permite generar consultas directamente desde cualquier lugar, aunque recomendamos no utilizarlo en controladores.

## $view

Contiene el resultado del componente VIEW (si se hizo un force_cdc este prametro puede llegar a ser nulo, depende completamente de la función de la nueva librería cargada).

El actual view devuelve una instancia de si mismo, que le permite asignar variables, y cargar plantillas directamente desde cualquier lugar, aunque recomendamos no utilizarlo en modelos.

## $models

Contiene un listado de los modelos cargados automáticamente o manualmente.

## $session

Contiene arreglo asociativo con las variables de session (Objetos de tipo sessionVar, vea la [referencia de inputVars](https://github.com/alexander171294/phpquery/wiki/Ref%23inputVars%5BES%5D))

## $post - $get - $request

Contienen arreglos asociativos con las variables de post, get, y request (objetos de tipo postVar, getVar, requestVar, respectivamente, ver la [referencia de inputVars](https://github.com/alexander171294/phpquery/wiki/Ref%23inputVars%5BES%5D)).

## $cookie

Contiene un arreglo asociativo con las variables de cookies (Objetos de tipo cookieVar, vea la [referencia de inputVars](https://github.com/alexander171294/phpquery/wiki/Ref%23inputVars%5BES%5D))

## $globals

Contiene un arreglo con información global (y se pueden cargar datos personalizados).

Por el momento (versión 1.0-RC1) contiene los siguientes valores:

['controller'] nombre del controlador actualmente ejecutado

['fileController'] nombre del archivo que contiene el controlador actualmente ejecutado.

## $isPost

Propiedad que tiene el mismo efecto que la función isPost()

# Otros detalles

## Diferencia de terminología

En esta sección se hace referencia a Obsoletos como funciones que aún pueden utilizarse pero fueron reemplazadas por nuevas y no se recomienda la utilización de las funciones obsoletas, sin embargo la utilización de las mismas no genera ningún tipo de error, tampoco incompatibilidad.
Cuando hacemos referencia a funciones descontinuadas son aquellas que literalmente ya NO EXISTEN, por lo que la llamada a las mismas causan un error, en esta sección se dejará la última versión de PHPQuery que soporta estas funciones (como obsoletas pero de igual forma lo soportan), para que en el caso de que una actualización haya dejado un código sin funcionar usted pueda regresar a una versión anterior estable, o una versión LTS que soporte esto.
LTS hace referencia a versiones de soporte extendido que aceptan muchas funciones viejas pero con los últimos cambios disponibles.

## Obsoletos

### attach_header

Función equivalente a _::define_autocall pero sin el segundo parametro que muestra el consumo, esta función es anterior a la versión 1.0-RC1 y fué reemplazada por define_autocall en una instancia prematura del desarrollo.

La funcion contraparte attach_footer puede ser reemplazada en un futuro por define_autocall_end

### load_requires

Función que cargaba algunos componentes, que actualmente se cargan por _::declare_component, en códigos viejos aún puede utilizarse por lo que se mantiene 

## Descontinuados

por el momento no hay funciones descontinuadas.