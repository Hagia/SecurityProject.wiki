# Introducción
Este proyecto esta dirigido a la clase de Seguridad de la Universia Icesi, área de ing. de sistemas.
Principalmente este proyecto se resolvió por la necesidad de aprender mas sobre el envío de información encriptada. 
## Como se hizo
El proyecto final esta conformado por dos proyectos; Proyecto Server y Proyecto Cliente.
El proyecto Cliente es bastante censillo, consta de un cliente que se conecta a un socket con su respectivo puerto, y este es direccionado a un servidor que estará escuchando todas las peticiones del cliente.
El proyecto Servidor aparte de escuchar las peticiones, le da manejo a estas peticiones de la siguiente manera:
* Cuando el cliente se conecta al servidor, este ultimo procesa una clave publica y una privada (RSA), y responde al cliente con la clave publica.
* Cuando el cliente tiene la clave, este tiene la libertad de enviarle al servidor un archivo.
* Cuando el cliente este enviando un archivo, este lo inscripta con la llave publica y lo envía por el Buffered del Sokect al servidor; con su respectiva cabecera para verificar que tipo de petición es, y con su respectivo hash (sh1) para validar la correctitud los bytes.
A continuación se muestra un diagrama de secuencia que detalla lo anteriormente explicado.
## Diagrama de sequencia 
![](https://drive.google.com/uc?export=view&id=1ps2pwMAoYf9zSeKyS0IQn2AvjC1cZ5Gk)
# Dificultades
La mayor dificultad encontrada fue poder enviar archivos por medio de los sockets, ya que estos presentaban no se cerraban y la infomarcion se enviaba incompleta, al final presento errores pero se pudo solucionar acomodando los flujos de los buffered.
# Conclusión
Lo que podemos concluir de esta aventura, es que hacer un sistema seguro es de un trabajo arduo y no es 100% seguro. A medida que se avanzaba en el proyecto, pensábamos si en realidad lo que estábamos haciendo era lo mas seguro. Al final con muchas inseguridades podemos aprender a hacer un sistema mas seguro.