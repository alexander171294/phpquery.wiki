Elige otro idoma: [Ingles](https://github.com/alexander171294/phpquery/wiki)

Bienvenido a la wiki de PHPQuery, aquí puedes obtener todos los detalles, información sobre el código y todo lo que necesites!

Primero te comentamos que estas viendo la pagina en español si buscas otra página puedes ver los links arriba

Segundo te diremos que la versión actual es la 1.0 RC-1

Las páginas que te pueden interesar:

* [Referencias Generales](https://github.com/alexander171294/phpquery/wiki/References%5BES%5D)
* Guia para principiantes (Para principiantes)
* Guia de introducción (Para programadores con conocimiento previo)
* Advanced Guide (Para programadores que necesitan más detalles)
* [Errores Comunes](https://github.com/alexander171294/phpquery/wiki/Ref%23CommonMistakes%5BES%5D)
* [Guía de actualización](https://github.com/alexander171294/phpquery/wiki/Guide%23Update%5BES%5D)

**Ejemplos** en la carpeta examples

### Versionado

Explicaremos como creamos las versiones para que tenga una mejor idea de la terminología:

**[Primary]**._[Secondary]_

El primer número es un numero que incrementa con una cantidad de cambios importantes, de una versión 1 a una versión 2 hay muchos cambios de diferencia.
El segundo numero es un numero que incrementa con algunos cambios, de una versión 1.1 a una versión 1.2 no hay tantos cambios.

**-RC**_[x]_

Una versión RC es una versión que todavía no cuenta como "final" sino que está casi lista, pero estamos esperando algunas cosas, de una 1.2-RC1 a una 1.2-RC2 pueden haber cambios de concepto o pequeños cambios, RC es el termino de "candidato para versión final" (en ingles Release Candidate).

**-LTS**

El agregado de -LTS es para una versión con soporte extendido (Long Term Support en inglés), en otras palabras una versión que agrega LTS es aquella que soporta TODAS las funciones descontinuadas (aquellas que no están más en el código) es una versión un poquitito más pesada del framework porque tiene muchos alias de funciones viejas que se descontinuaron.
La idea de estas versiones es que aquellos que tienen un código viejo y no pretenden adaptarlo a la nueva versión, y tienen funciones descontinuadas, al actualizar a una versión común, conseguirán un montón de errores. Entonces deben usar una versión vieja, cada cierto tiempo se lanza una versión LTS que permite a aquellos que están con viejas versiones actualizarse a los ultimos cambios y medidas de seguridad sin que de errores.

Normalmente no se descontinúan versiones, puede que cambien para mejor algunas cosas pero siempre manteniendo la compatibilidad con versiones viejas.

**-STL**

Las versiones -STL son versiones consideradas como "estables" es decir fueron probadas en muchos proyectos y funcionan bien, aveces las nuevas versiones no STL pueden incorporar problemas de ultimo momento, luego de ser probadas bastante con algunos pequeños ajustes se les otorga el titulo de STL

**-sSTL**

Las versiones -sSTL son versiones consideradas como "super estables" también como aquellas versiones finales de una gran rama de versiones, por ejemplo la última version 1.x antes de pasar a 2.0 se podría considerar como -sSTL

Hay que estar atento a la nomenclatura de las versiones porque gracias a ello pueden ver a simple vista el tipo de framework que se encontrarán, si esta razonablemente probado (-STL), si es una última versión antes de grandes cambios (-sSTL), si es una versión casi lista (y casi beta) (-RC[x]), si soporta funciones que ya no te andan en las ultimas versiones (-LTS), etc.