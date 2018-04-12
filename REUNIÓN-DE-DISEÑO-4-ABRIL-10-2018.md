## Tareas asignadas propiamente para esta entrega intermedia: 
+ Programación de la entidad física usando el EPROM: Carlos Sarmiento
+ Programación de comunicación con el arduino a través del Hub: Sergio Guzmán
+ Programación de un componente de software REST para poder enviar peticiones de claves a la entidad física a través del hub: Sergio Cárdenas
+ Gestión de las claves de usuarios: Julián Manrique
+ Gestión de los horarios de acceso: Sebastián Díaz
## Tareas pendientes del experimento 1: 
+ Correr el hub en una sola máquina (node-red y mosquitto): Sergio Guzmán
+ Agregar el componente de "zonas" a toda la arquitectura: Sergio Guzmán
+ Persistencia de la entrada normal de una persona a la residencia Todos. Se considera que esta tarea particular se realizará si sobra tiempo, puesto que aun no es una exigencia y porque no es vital para esta entrega. 
## Protocolo de comunicación de la entidad virtual con el Arduino:
En el tópico [id del arduino].recibir se enviarán los mensajes a la entidad física de cambio de claves que pueden ser de alguno de estos formatos: 
+ NEW_PASSWORD;[Índice del arreglo];[Clave de cuatro digitos]
+ CHANGE_PASSWORD;[Índice del arreglo];[Clave de cuatro digitos]
+ DELETE_PASSWORD;[Índice del arreglo];[Clave de cuatro digitos]
+ DELETE_ALL;