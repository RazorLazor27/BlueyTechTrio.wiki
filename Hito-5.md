## Inspección de Codigo Sonarqube

Después de la ejecución del software para inspeccionar el código, se obtuvieron los siguientes resultados:

![Vision general](https://github.com/user-attachments/assets/632fe0d4-df22-42bd-b89a-39a6e12f4331)


Profundizando en estos numero obtuvimos los siguientes detalles a mejorar:

![Severidad Alta](https://github.com/user-attachments/assets/d14fbdbe-dccf-4bad-a903-649aee7b11f6)


La mayoría de los problemas de seguridad alta tenían que ver con seguridad y la toma de datos proporcionados por el usuario a la hora de insertarlos en la base de datos, por lo que como equipo decidimos arreglar todos esos problemas en la HU [#15](https://github.com/RazorLazor27/BlueyTechTrio/issues/17)

Continuando con la inspección llegamos a los siguientes problemas a arreglar:

![Caso particular Medio](https://github.com/user-attachments/assets/bc66a321-2e6c-49e8-9242-8a9d1f79ffb9)

Aquí ocurre un par de problemas interesantes, la mayoría de los errores en esta sección están ligados a la manera en que están estructuradas las librerías open-source que se utilizan para este programa (la carpeta node_modules para ser exactos). Por lo que la gran mayoría de estos errores están fuera de nuestro alcance a la hora de poder arreglarlos, ya que las implementaciones que tengan estas librerías son hechas a mano y desconocemos si modificando algún punto ahí generaría otros problemas más adelante en el programa. Por lo que como equipo hemos decidido que obviaremos estos quality issues de momento, no tenemos la capacidad para crear nuestras propias librerías base para poder resolver este tipo de problemas.


Dicho esto, en las branches [#18](https://github.com/RazorLazor27/BlueyTechTrio/pull/18) y [#19](https://github.com/RazorLazor27/BlueyTechTrio/pull/19) se arreglan los problemas de seguridad, quedando así la página actual:

![Post arreglar severidad alta](https://github.com/user-attachments/assets/01cc3ed1-62ff-4bcc-8e03-3b5d0930728c)



## Mejoramiento de HU

Como se menciono en el punto anterior, los quality issues que fueron corregidos estan en los siguientes links:
- [#18](https://github.com/RazorLazor27/BlueyTechTrio/pull/18)
- [#19](https://github.com/RazorLazor27/BlueyTechTrio/pull/19)

#19 es una continuación de los arreglos comenzados en #18

## Pruebas de carga Jmeter

Para las pruebas de carga, utilizamos el software de Apache Jmeter. Aqui, los endpoints que decidimos probar fueron los endpoints de: 
- Login
- Creacion de Pacientes

Escogimos estos 2 endpoints para realizar las pruebas ya que consideramos que en un ambiente natural, serían los 2 puntos mas utilizados por un hospital.

En la carpeta /loadtest se pueden encontrar imagenes con los graficos e un par de archivos .csv con los datos pertinentes a las pruebas.
Cabe destacar que nuestra API paso sin problema los tests de carga en los 2 puntos, manteniendo consistencia a lo largo de todos los casos de prueba.
El response time se mantuvo bajo y el promedio fue más que razonable para los casos probados (en promedio 120 milisegundos de respuesta para todas las pruebas), consideramos que se logró el resultado esperado ya que no tuvo problemas para manejar distintos tipos de cargas en tiempos de espera mínimos.

Un punto que cabe destacar de nuestras pruebas es que se las hicimos a la API levantada de manera local, esto es mencionado debido al hecho de que tenemos una [página web](https://demo.blueytechtrio.site/) donde tenemos levantado nuestro repositorio de manera online utilizando los servicios de Amazon AWS, se podrían haber hecho las pruebas de carga a la API web que tenemos pero consideramos que sería innecesario ya que los servicios gratuitos que ofrece la compañía son bastante limitados en términos de recursos disponibles, por lo que las pruebas solo habrían incurrido en la posibilidad de gastar los accesos gratis que te entregan y obtener tiempos de respuesta bastante bajos.


## Volver a estimar las HU's 

Para la estimación de HU's utilizamos la página [planningpokeronline.com](https://planningpokeronline.com/)

Se nos pide volver a estimar las 4 HU restantes, pero como ya terminamos la mayoría, solo tuvimos que volver a estimar 3 de estas.

![image](https://github.com/user-attachments/assets/ba54cb7b-23af-4bf9-b7a5-6345a8d2a580)

Como se puede ver en la imagen y comparándolo con los resultados del Hito 2, todos los story points han sido reducidos en varios puntos.
Las diferencias de estas estimaciones se deben principalmente a que el equipo se ha acostumbrado a lo largo de las semanas a JavaScript y por ende se entiende de mejor manera el tiempo que las HU deberían durar


La precisión de las HU fue un poco dispersa, los tiempos empleados en resolver los problemas fueron pesimistas al principio y luego se empezaron a ajustar hacia abajo a medida que el equipo se acostumbró al software que se utilizaba
