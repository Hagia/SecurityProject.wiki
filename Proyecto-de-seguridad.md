# Introducción
Este proyecto es la entrega final para la clase de Seguridad de la Universia Icesi, área de ingeniería de sistemas.
Este proyecto tiene como objetivo aprender más sobre el envío de información encriptada usando el API de Java para la implementación de algoritmos estándar usados en todo el mundo.
## ¿Cómo se hizo?
El proyecto final esta conformado por dos proyectos; Proyecto Server y Proyecto Client.
El proyecto Cliente es bastante sencillo, consta de un cliente que se conecta a un socket con su respectivo puerto y host, y cuyas peticiones serán atendidas por un servido corriendo en el puerto y host especificados.
La comunicación entre servidor y cliente se orquesta mediante un mensaje conformado así:
1. **Cabecera del mensaje:** contiene el tipo de petición que debe atender el servidor o la respuesta dada por este al cliente, en caso de que sea necesaria.
2. **Cuerpo del mensaje:** contiene la información relevante que deben tener las solicitudes del cliente o la especificación de la respuesta del servidor respecto de una solicitud.
Para estructurar el mensaje, la cabecera se separa del cuerpo por dos saltos de línea.

El servidor le da manejo a las peticiones de la siguiente manera:
* Cuando el cliente se conecta al servidor, este ultimo procesa una clave publica y una privada con el estándar RSA y responde al cliente con la clave publica.
* El cliente envía la suma mediante un mensaje con el encabezado "SHA" y cuerpo igual a la suma de verificación del un archivo seleccionado previamente.
* El cliente encripta el archivo con la clave pública del servidor mediante un mensaje con el encabezado "TRANFERIR ARCHIVO" y cuerpo igual a los bytes correspondientes al archivo encriptado. Cuando el mensaje llega al servidor este los desencripta, lo guaarda y calcula la suma SHA-1 para luego compararla con la suma de verificación recibida.
* Por último el cliente envía un mensaje para pedir el resultado de la verificación y termina su ciclo de vida.
A continuación se muestra un diagrama de secuencia que detalla lo anteriormente explicado.
## Diagrama de sequencia 
![](https://drive.google.com/uc?export=view&id=1ps2pwMAoYf9zSeKyS0IQn2AvjC1cZ5Gk)
# Dificultades
La mayor dificultad encontrada fue poder enviar archivos por medio de los sockets, ya que estos no se cerraban y la información se enviaba incompleta, al final presentó errores pero se pudo solucionar añadiendo el método que pide al servidor que envía el resultado de la comprobación de las sumas de verificación.
# Conclusión
Lo que podemos concluir de esta aventura, es que hacer un sistema seguro es de un trabajo arduo y no es 100% seguro. A medida que se avanzaba en el proyecto, pensábamos si en realidad lo que estábamos haciendo era lo mas seguro. Al final con muchas inseguridades podemos aprender a hacer un sistema mas seguro.