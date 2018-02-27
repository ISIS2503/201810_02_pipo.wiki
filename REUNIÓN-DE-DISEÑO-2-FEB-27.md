Decisiones de diseño en MQTT:
<Nombre de conjunto>/<Categoría de evento>/<Tipo de error>/<Apartamento>

Se define categoría de evento como: fallo o emergencia.

Se define como tipo de error al tipo de emergencia o fallo respectivo.

Tipos de código enviados por el Arduino:
*0: Apertura normal
*1: Puerta abierta
*2:Apertura sospechosa
*3: Apertura no permitida
*4: Batería Crítica

Modelo de mensaje para esta entrega: <Id de la cerradura>\t<Tipo de emergencia>

Filtros para el alcance de esta entrega:
-Propietario: Nombre de conjunto/+/+/Número de apartamento
-Seguridad: Nombre de conjunto/#
-Yale: #
-Administrador: Nombre de conjunto/#
