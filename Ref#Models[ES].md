# Indice

# Referencia Modelos

## Introducción
Los modelos son muy simples, e incluso pueden ser creados automáticamente sin gastar tiempo en ellos (revisar referencias Helper).

Se basan en una pequeña clase que representa a la tabla en cuestión, 

`class categoria_gif extends table`

Donde categoria_gif es el nombre de la tabla, luego hay que crear una propiedad publica por cada campo existente.

`public $id_gif;`

`public $id_categoria;`

Adicionalmente es necesario declarar una propiedad primaryKeys para establecer la clave o las claves primarias.

**Atención** Las claves primarias no necesariamente deben ser las mismas que en la tabla, por favor revise la sección de "constructor" de las referencias de ORM en esta misma página, para saber como funcionan las pk.

## Obtener un registro

La obtención de un registro es muy sencilla simplemente en el controlador cree un objeto de la clase correspondiente, para el ejemplo anterior sería el siguiente código:

`$miRegistro = new categoria_gif('id')`

el parametro del constructor puede ser de 3 formas, 1° un valor correspondiente al id (int o string) para crear un objeto usando ese id. 2° un arreglo de valores (en caso de tener más de una clave primaria definida en la clase, debe poner en orden de aparición de las claves) 3° nulo (en caso de crear un registro nuevo simplemente escriba null o no ingrese ningún parametro)

En caso de crear un nuevo registro new categoria_gif(); usted puede asignar los valores y luego llamar a la función para guardar los cambios.

## Utilización de un registro

una vez creado el objeto como en el ejemplo anterior usted puede acceder a los parametros para obtener los valores del registro, cambiarlos, y hacer lo que le plazca con ellos (en caso de ser un registro nuevo todos los parametros estarán vacíos)

Luego de manipular los datos puede volcar los datos en la tabla llamando al método save:

`$miRegistro->campo = 'valor';`

`$miRegistro->save();`

En caso de ser un registro nuevo $miRegistro->save() devolverá el id correspondiente (solo en caso de tener un autoincrement y ser un solo primaryKey)

## Obtener multiples registros

Puede utilizar getAll() para obtener todos los registros de la tabla (método estático) tenga en cuenta que puede adaptarlo a sus necesidades (para más información dirigirse a referencias ORM).

`categoria_gif::getAll()`

Si necesita obtener de una forma específica puede crear su propio metodo estático para obtener por ejemplo un count

`static public function countAllRecords()`

`{`

   `// my code`

`}`

Tenga en cuenta que tiene acceso a una instancia de PDO conectada a la db en _::$db y puede llamar a los metodos de la clase nativa de PHP pdo para crear su función o llamar a parent::getAll con modificadores específicos para obtener su registro.

getAll devuelve un arreglo de datos (resultado de fetchAll de pdo), para crear los objetos correspondientes puede utilizar _::factory de phpQuery que creará un arreglo de todos los objetos de la siguiente forma:

`$objetos = _::factory(categoria_gif::getAll(), 'PRIMARY_KEY', 'NOMBRE_CLASE')`

donde primary_key es la clave por la cual se crearán los objetos de NOMBRE_CLASE y NOMBRE_CLASE es el nombre de la clase que se instanciará para cada objeto (usted puede mezclar los resultados de una tabla para crear objetos de otra si lo desea).

Para más información sobre factory por favor dirigirse a referencias de Core/PHPQuery

# Referencia ORM

## Table __construct()

`__construct($ids = null)`

La variable $ids puede contener un valor nulo, un string o int con el valor del id a crear, o un arreglo en caso de tener más de una primaryKey.

Hay que tener en cuenta lo siguiente, la propiedad primaryKeys es utilizada unicamente para la obtención de los registros, es decir, que depende de como esté definida el constructor creará los objetos, si usted tiene dos claves primarias definidas necesita enviar como parámetro ambas claves primarias (ambos valores), usted debe analizar si en la mayoría de los casos utilizará ambas claves primarias o una sola, si usted en la mayoría de los casos utilizará una específica u otro campo que no sea PK, para crear los registros, es importante que defina de esa forma las PK, luego para casos excepcionales puede utilizar un filtro y una función específica para crear el objeto.

En caso de ser mas de una PK usted necesita crear un arreglo que coincidan el orden de los valores con el orden de la definición de private primaryKeys = array('primaryKey1', 'primaryKey2'); etc.

Luego en el constructor debe poner new myTable('value of PK1', 'value of PK2') si no agrega la misma cantidad de parametros que primaryKeys usted obtendrá un error de nivel eORM3 FATAL que frenará la ejecución del código.

## Table populate()

Esta función fué diseñada para un entorno privado, no obstante si por algún motivo usted cree que los valores del registro cambiaron y quiere volver a recolectar todos los valores en el objeto correspondiente puede llamar a populate, tenga en cuenta que todos los cambios que haya realizado serán ignorados y se volverá el objeto al estado que se encuentra el registro en la db.

También puede ser útil si usted necesita devolver el objeto al estado actual del registro en la db, si usted lo alteró pero no le interesa guardar los cambios e incluso quiere regresar al valor previo puede utilizar populate, pero tenga en cuenta que genera consultas a la db y un consumo de recursos extras que se puede evitar.

`$miObjeto->populate()`

## Table save($showPopulateError = false)

Save le permite volcar todos los cambios realizados al registro correspondiente, en caso de ser un registro nuevo la función save ejecutará un insert, en caso de existir el registro ejecutará un update, si usted realiza lo siguiente:

`$objeto = new Modelo()`

`$objeto->campo = 'valor';`

`$objeto->save();`

`$objeto->campo = 'nuevo valor';`

`$objeto->save();`

La primer llamada a save ejecutará un insert, y además devolverá el id autoincremental (en caso de existir)

La segunda llamada ejecutará update sobre el registro previamente insertado, cambiando el valor previamente seteado.

## Table delete()

La función delete elimina el registro correspondiente (independientemente de si se ejecutó save)

`$objeto = new model(12);`

`$objeto->delete();`

El ejemplo eliminaría el registro con pk = 12 de la tabla model.

## Table getAll()

## Control de errores

# Referencia Helper

## Introducción

# Referencias CDC

## Introducción