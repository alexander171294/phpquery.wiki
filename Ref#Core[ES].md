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

## declare/define_controller

La referencia de las funciones define_controller y declare_controllers son propias del manejo de controladores y puede verlas en la [pagina de referncias de controladores](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D)

## declare_model

### Objetivos

Función diseñada para cargar los modelos necesarios para la ejecución del código, en la versión 1.0 RC-1 y todas las siguientes versiones se implementó la carga automática de estos modelos, cuando usted instancia un objeto de una clase inexistente se trata de cargar el modelo correspondiente.

### Detalles

Actualmente no es necesaria la utilización de esta función, es ejecutada automáticamente a la hora de cargar un modelo, de modo que usted no necesita llamar dicha función, de igual forma sigue existiendo porque el sistema de carga automática utiliza esta función para cargar aquellos modelos no cargados.

No obstante si usted desactiva el sistema de carga automática por cualquier conflicto necesitaría llamar a dicha función para cargar todos los modelos.

Si ejecuta la función antes de la carga automática, la carga automática para dicho modelo no se ejecutará.

### Ejemplos

`_::declare_model('nombreModelo');`

## declare_extra

### Objetivos

Carga un archivo de la carpeta extras evitando la carga multiple en caso de redirecciones y otros. El objetivo de estos archivos es incorporar funciones de uso común que no se deseen implementar como componente sino simples funciones propias para ayudar al desarrollo de un proyecto específico.

### Detalles

Permite por su parametro cargar archivos una sola vez por ejecución de la carpeta "extras" definida en coreData. Similar a require_once pero todos los archivos cargados son "logueados" para en un futuro crear una función que liste todas los archivos cargados y su motivo (para poder debuguear, analizar y optimizar los códigos)

### Ejemplos

_::declare_extra('archivo');

## declare_component

## define_autocall

## execute

## attach_footer

## isPost

## factory

## redirect

## Cost

### Set_time

### get_cost

### saved_costs

# Propiedades

## $db

## $view

## $models

## $session

## $post - $get - $request

## $cookie

## $globals

## $isPost

# Otros detalles

## Obsoletos

### attach_header

### load_requires