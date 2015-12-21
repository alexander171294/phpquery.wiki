# Errores comunes

## El framework no funciona

### Syntax error, unexpected '.' 

Core.php declare_controller: Este error ocurre porque tu versión de php (anterior a 5.6) no soporta el operador T_ELLIPSIS, para solucionar este error debes actualizar tu versión de php a una superior.

## Mi código genera error

### Ver página de errores
Si no sabes por qué tu código tira error o qué significa ese error puedes revisar nuestra [página de errores](https://github.com/alexander171294/phpquery/wiki/Ref%23ErrorHandler%5BES%5D), si tu error no está ahí, y no pertenece a php, revisa en la sección de El framework no funciona, si no se encuentra ahí, por favor inicia un issue