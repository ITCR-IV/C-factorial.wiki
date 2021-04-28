# Tipo de estructuras Implementadas
Las estructuras de datos implementadas son:
* Maps
* Vectores

A continuación se explica como se utilizan dichas estructuras, para el desarrollo del C! IDE.


## Maps

### ¿Dónde y por qué? se utilizan

La implementación de los maps es en servidor, ya que este al iniciar hace un `malloc()` del espacio total que va a administrar, y para colocar los objetos que el IDE le pide que guarde este utiliza mediante keys su ubicación

### Descripción de la estructura de datos

Los Maps son estructuras de datos que utilizan una clave para acceder a un valor, estos se componen de dos elementos, las llaves y el valor mapeado. Las llaves corresponden a elementos unicos que identifican los valores. Mientras que el valor mapeado es el contenido de cada llave.


## Vectores

### ¿Dónde y por qué? se utilizan

En el servidor fue implementado los vectores con el fin de acomodar las variables en orden de memoria.

### Descripción de la estructura de datos

Los vectores son estructuras de datos similares a los arreglos, sin embargo, estos se diferencian a que pueden crecer y decrecer dinamicamente. Los vectores son un conjunto de objetos de tamaño variable