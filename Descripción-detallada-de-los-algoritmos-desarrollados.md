
# Clases destacables y métodos

A continuación se dará una explicación clases más importantes y métodos del proyecto.

## Clases MServer y MainWindow

Cabe destacar estas clases, ya que son las clases principales del programa que llaman tanto al servidor como al cliente e interfaz

## MainWindow

La clase MainWindow es la encargada de contener todos los widgets de la interfaz grafica, esta permite al usuario ingresar texto y ver el comportamiento del mismo.

### Funcionamiento de la clase

* Abrir archivos
* Guardar archivos
* Ejecutar código
* Añadir líneas al RAM live view

## ServerManager

El ServerManager es un singleton que permite conectarse y comunicarse con el servidor. Además, permite enviar los json al servidor para que le administre la memoria.

### Funcionamiento de la clase

* Conectar al servidor

el método `connectSocket()` permite asignar un socket a un puerto para conectarlo al servidor. Esta conexión se realiza dentro de la misma red local. 

* Escuchar y escribir al servidor

Los métodos `listenServer()` y `sendJson(std::string jsonStr)` permiten a la clase ServerManager escuchar los mensajes del servidor y enviar los json string.


## MServer

Esta es la clase donde se crea el servidor, se generan los atributos e hilos necesarios para mantener la conexión y poder escuchar peticiones del cliente y manejarlas debidamente. El servidor escucha, decodifica, actualiza la memoria y responde. Se encarga de administrar la memoria del C! IDE y mantiene actualizado el RAM live view

### Funcionamiento de la clase

* Esperar al cliente

El método `request(sockaddr_in address, int serverSocket)` es el que se encarga de correr el hilo que siempre se mantiene a la escucha de nuevas peticiones del cliente. Ademàs, se encarga de manejar la conexión del cliente, recibir el mensaje y pasarlo a un objeto UpdateInfo

## JsonEncoder y JsonDecoder

Estos algoritmos permiten traducir los json a json String y viceversa. Para ello se utiliza la librería nlohmann/json.hpp. Esta librería permite fácilmente la conversión de estos objetos para su manejo posterior.

### Funcionamiento de la clase

* Decodificar json string

El método `decode()` toma el json en forma de string proveniente del servidor y lo transforma en un objeto de la clase UpdateInfo.

* Codificar json string

El método `encode()` toma un objeto de la clase UpdateInfo y lo transforma en un json string.

## Interpreter

Esta clase interpreta las declaraciones que reconoce el Parser. Con el fin de sabe que hacer y alojar memoria en el servidor o ejecutar una operación aritmética.

### Funcionamiento de la clase

* Aritmetica 

El método `arithmetic(char operation, Token op1, Token op2)` es el encargado de interpretar los Token y realizar las operaciones aritméticas correspondientes

## Lexer

El Lexer se encarga de leer el código e ir asignando tokens dependiendo de las palabras, números o signos que vea. 

### Funcionamiento de la clase

* Analizador Lexico

El metodo `getNextToken()` analiza cada posicion del codigo con el fin de asignar los Tokens correspondientes para que puedan ser interpretados posteriormente.

* Busqueda

Para identificar los diferentes tipos de datos se implementa los metodos `findString()`, `findId()`,`findNumber()`  


## Parser

La clase Parser se encarga de formar las líneas de código y reconocer sus declaraciones 

### Funcionamiento de la clase

* Eat

El metodo `eat(string tokenType)` se encarga el procesamiento de tokens, Cuando el parser esta a la espera de una expresion, se llama este metodo para verificar so el siguiente token es el esperado, en caso contrario se obtiene una exepcion y el lexer avanza al siguente token.

* Nueva variable

Para declarar una nueva variable que no sea un "struct" se utiliza el método `declaration()` 

* Resultados

Para obtener el resultado de una operación aritmética se utiliza el método `return_expression()` el cual dependiendo del tipo del token que este manejando en ese momento realiza la operación aritmética correspondiente llamando al método del interpreter

