
# Clases destacables y métodos

A continuación se dará una explicación clases más importantes y métodos del proyecto.

## Clases Server y MainWindow

Cabe destacar estas clases, ya que son las clases principales del programa que llaman tanto al servidor como al cliente e interfaz

## MServer

Esta es la clase donde se crea el servidor, se generan los atributos e hilos necesarios para mantener la conexión y poder escuchar peticiones del cliente y manejarlas debidamente. El servidor escucha, decodifica, actualiza la memoria y responde. Se encarga de administrar la memoria del C! IDE y mantiene actualizado el RAM live view

### Funcionamiento de la clase

* Esperar al cliente

El método request(sockaddr_in address, int serverSocket) es el que se encarga de correr el hilo que siempre se mantiene a la escucha de nuevas peticiones del cliente. Ademàs, se encarga de manejar la conexión del cliente, recibir el mensaje y pasarlo a un objeto UpdateInfo



