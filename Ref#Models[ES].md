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

## Table populate()

## Table save()

## Table delete()

## Table getAll()

## Control de errores

# Referencia Helper

## Introducción

# Referencias CDC

## Introducción