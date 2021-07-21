# Descripción del Proyecto

El presente proyecto es elaborado con el fin de realizar un programa o aplicación que sea capaz de simular la funcionalidad de un RAID 5 mediante una conexión cliente / servidor. Es importante recalcar que los archivos se envían haciendo uso de clientes (saSEARCH) y un servidor (Controller Node) y que a la hora del envío, los archivos (libros) seleccionados se dividen en n partes y cada parte se almacena de forma individual en los nodos creados por el usuario.

Dicho software se realiza como un proyecto asignado por el profesor correspondiente del curso de Redes y Comunicación de Datos, dado a que se necesita evaluar lo visto en clases.

El proyecto es desarrollado en el I ciclo del curso lectivo 2021, los desarrolladores son: Bryan, Hansel y Víctor.

El software realizado en el lenguaje de programación JAVA , contiene dos proyectos: CLIENT_RAID5 y SERVER_RAID5.

CLIENT_RAID5 (saSEARCH) cuenta con la parte gráfica y es donde los usuarios se pueden conectar al servidor, interactuar enviando y recibiendo archivos (libros) desde / hacía el servidor.

SERVER_TFTP (Controller Node) cuenta con algoritmos para poder levantar un servidor y llevar a cabo las peticiones de los diferentes usuarios (Clientes).