# ¿De qué trata?

C! es un pseudo lenguaje derivado de C++, el cual necesita de un IDE para su funcionamiento. Es por ello que en este proyecto se desarrolla un IDE que permite la programación y interpretación del código en C!


# ¿Cómo funciona el IDE?

El C! IDE contiene diferentes modulos que permiten su funcionamiento, tales como el stdout,application log, RAM live view y el servidor. Para poder ejecutar codigo usa de un interprete, el cual se encarga de revisar un sintaxis y solicitar memoria en caso de ser necesario.


Describir partes:

* stdout: este modulo permite mostrar todas las llamadas a la funcion que imprime, funciona como standard output

* application log: Cuando ocurren errores, llamadas al servidor o eventos internos estos seran mostrados en este modulo. Utilizando el framework de log4cxx.

* RAM live view: Mendiante este modulo se puede observar el estado de la memoria RAM a tiempo real

* Servidor: La memoria RAM es administrada en una aplicacion externa que se encarga de mappear todas las variables declaradas.


***



# Aspectos técnicos del proyecto

El lenguaje que se utiliza para desarrollar el proyecto es C++ , además se utiliza la biblioteca  por defecto de c++, además de importar las bibliotecas externas:

* Qt 
* nlohmann/json.hpp
* log4cxx




# Implantación de elementos del curso CE1103

Para el desarrollo del proyecto se utiliza las prácticas de programación de:

* Programación Orientada a Objetos
* Diagramas de Clase
* Planificación y Modelización 
* Patrones de Diseño
* Manejo de memoria

Por último para la planificación y modelización del proyecto se realiza con Jira.
