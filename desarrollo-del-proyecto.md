Hito 2:

para el desarrollo de este hito usaremos la historia de usuario de "Filtrado de horas por Rut" , ya que esta historia de usuario tiene relación directa con lo antes realizado en el desarrollo del proyecto que es la visualización de todas la citas medicas que se tienen registradas para ese día, sirviendo esta parte como un complemento para el mejoramiento de lo que teníamos anteriormente , también sirvió para agregar nuevos atributos a las clase que ya teníamos, como por ejemplo se agrego a la clase hora el estado de la hora , medico que lo deriva , los motivos de la cita y si tiene Fonasa.

Las partes que se modificaron del proyecto son verpefil.js , hora.js de Routes y horas.controllers.js Hora.js de models

Hito 4:

Para el desarrollo del hito 4 se buscaron solucionar los problemas encontrados basados en las pruebas unitarias que dieron error o un valor diferente al esperado en el desarrollo de la prueba , por ejemplo en el caso de las pruebas relacionadas a las fichas de los pacientes en el cual se debe mostrar la ficha se arreglo los datos almacenados para adecuarse a las condiciones establecidos por el grupo del proyecto y se verificaron los campos pertenecientes a la ficha, en el caso de las pruebas relacionas a las horas medicas se estableció una forma para referirse en cada campo perteneciente a la hora de un paciente, también como forma para de impedir que se agreguen hora en horarios no permitidos que seria fuera de los rangos de 8:00 y 16:00 (según lo mencionado por el cliente) , también en los campos de Fonasa y tipo de examen se pide seleccionar si tiene o no Fonasa y cual es su tipo de examen , para así evitar problemas a futuro de ingresar exámenes no existentes, aparte se cambio el tipo de dato que se pueden ingresar en el apartado de hora y fecha para acomodar mejor los datos y facilitar el proceso de agendar una hora de los pacientes al reordenar la forma en que se presentan los cuadrados que se deben rellenar para crear un hora.

