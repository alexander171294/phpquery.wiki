# Indice

**Declare**
* [Uso general](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D#uso-general)
* [Detalles técnicos](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D#detalles-t%C3%A9cnicos)

**Define**
* [Uso general](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D#uso-general-1)
* [Detalles técnicos](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D#detalles-t%C3%A9cnicos-1)

**Execute**
* [Introducción](https://github.com/alexander171294/phpquery/wiki/Ref%23Controllers%5BES%5D#introducci%C3%B3n)

# Declare

## Uso general

El método declare_controller está diseñado para declarar la existencia de un controlador, generalmente es llamado antes del método execute() que inicia la ejecución del framework, la idea es proveer al framework de un listado de controladores válidos y las ubicaciones de los mismos como medida de seguridad para evitar los bugs de seguridad conocidos como RFI y LFI (Remote File Include y Local File Include respectivamente).

`_::declare_controller($file, ...$controllers);`

Donde el primer parametro es un string con el nombre del archivo, y el segundo una serie de strings con los nombres de los controladores existentes en ese archivo.

Ejemplo

`_::declare_controller('controladores', 'controlador1', 'controlador2', 'controlador3');`

## Detalles técnicos

Usted puede poner todos los controladores que quiera en archivos diferentes, tanto como utilizar distintas lineas declare_controller para un mismo archivo, es decir, usted puede hacer lo siguiente:

`_::declare_controller('archivo01', 'controlador1');`

`_::declare_controller('archivo01', 'controlador2');`

es equivalente a 

`_::declare_controller('archivo01', 'controlador1', 'controlador2');`

La ausencia de la declaración de un controlador da como resultado un error al ser llamado.

No necesariamente debe estar definido el controlador declarado, es decir no necesariamente tiene que existir la llamada a define_controller para los controladores declarados, pueden crearse sobre la marcha sin percibir error.

# Define

## Uso general

`_::define_controller('nombre', function(){})`

Es utilizado para definir al controlador en cuestión (previamente declarado).

Cuenta con un tercer parámetro booleano que de ser "true" (por defecto es false) genera un dump del consumo de la ejecución de ese controlador en específico. Similar a _::get_cost() (ver referencias de PHPQuery/Core)

Los archivos donde se establecen los controladores son llamados por demanda, es decir no se cargan si no se llama a un controlador definido en ese archivo.

## Detalles técnicos

si se define un controlador que no fue declarado no podrá ser ejecutado.

La función puede ser una función anonima como en el ejemplo o el nombre de una función existente, aunque se recomienda la utilización de funciones anonimas.

La redeclaración de un controlador NO ocasiona ningún error, simplemente sobre-escribe la definición anterior.

# Execute

## Introducción

La llamada al controlador específico se hace mediante el parametro de la función _::execute(), se utiliza las declaraciones para establecer la ubicación del controlador y posteriormente la ejecución del mismo.

Para más información sobre execute por favor revise la documentación y referencia sobre PHPQuery/Core

Siempre puede revisar las guías para comprender mejor el funcionamiento, estas páginas son referencias para que usted tenga presentes ciertos detalles.