## Concerns
1. Usability: 
Explicacion: El software debe ser util y cumplir con su proposito, en este caso es entre otras cosas el cumplir con permitir a pacientes solicitar hora medica en imagenologia y que los funcionarios del sector puedan acceder a la información correspondiente.
Analisis en nuestro proyecto: Para esto estamos implementando diversas funcionalidades que permitan cubrir los requerimientos del cliente tal como el poder solicitar hora para un examen mediante el software.

2. Performance: Se espera que el software tenga un buen rendimiento, debe ser eficiente y no presentar errores de funcionabilidad o caidas en su uso, al ser un sistema que se usará a diario y en un largo periodo de tiempo debe poder mantenerse estable.
Analisis en nuestro proyecto: 
Explicacion: Para esto se lleva a cabo numerosas pruebas al software antes de su entrega final, esto es aun trabajo en proceso a continuar implementando y optimizando las funciones ya listas.

3. Security: 
Explicacion: Se debe mantener la confidencialidad de los usuarios de forma que nadie sin autorizacion pueda acceder a informacion que no deberia.
Analisis en nuestro proyecto: Para esto estamos implementando un sistema de login que utilizaran los usuarios encargados en el area de imagenologia con a su vez restricciones segun cargo, ej: jefe de area puede manipular mas informacion que un tecnico medico

## Trade-offs:
Debido al tiempo limitado del proyecto no se puede implementar soluciones y una cantidad inmensa de pruebas todos los problemas que se presenten, bajando la calidad en pro de reducir el tiempo de trabajo

Estandarización de los valores en la base de datos al no permitir campos nulos en las diferentes clases involucradas, esto permitiendo una mejor estandarización de los valores, facilitando el procesamiento y análisis , pero disminuyendo la flexibilidad de datos , lo cual significa que un aumento en la complejidad en la validación de los datos ingresados permitidos.