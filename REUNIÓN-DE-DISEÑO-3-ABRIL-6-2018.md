Como en la anterior entrega no se tuvo en cuenta la apertura normal de puertas con su adecuada persistencia se tiene el siguiente cambio sobre el protocolo MQTT: 

1. Decisiones de diseño en MQTT: <Nombre de zona>/<Nombre de conjunto>/<Categoría de evento>/<Tipo de error>/<Apartamento>

Se define categoría de evento como: fallo, emergencia o apertura.

Se define como tipo de error al tipo de emergencia o fallo respectivo; en caso de que sea una apertura exitosa, este subtópico no se tiene en cuenta.

Tipos de código enviados por el Arduino: *0: Apertura normal *1: Puerta abierta *2:Apertura sospechosa *3: Apertura no permitida *4: Batería Crítica

Modelo de mensaje enviado para esta entrega: <Código del arduino>\t<Clave>

Filtros para el alcance de esta entrega: -Propietario: Nombre de zona/Nombre de conjunto/+/+/Número de apartamento -Seguridad: Nombre de zona/Nombre de conjunto/# -Yale: # -Administrador: Nombre de zona/Nombre de conjunto/#

2. Se va a sumir que la conexión de Node-Red con Mosquitto en la máquina 172.24.42.33 es equivalente al Hub de Yale. 
