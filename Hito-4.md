Las concerns mas importante que decidimos abordar como equipo fueron las siguientes: 

## Identificación de Concerns mas importantes

El grupo determino los siguientes concerns como los mas imporantes en los que se debería enfocar el proyecto:

* Modifiability. 
* Avalability 
* Performance  
 
Escogimos Modifiability porque es importante lograr entregarle al cliente la mayor cantidad de funcionalidad dentro de la pagina, atendiendo a las necesidades que este tenga, ademas de pensar en la configurabilidad de la pagina. También escogimos el concern de Avalability debido a que nuestro producto debe estar funcionando 24/7 ya que es un software orientado a hospitales, por lo cual es de critica importancia mantener el funcionamiento correcto y en caso de encontrar errores durante su uso, tener la capacidad de poder dejar registrado donde ocurrieron los fallos, ademas de detectarlos con anticipación y recuperarse de estos. 

Finalmente escogimos performance ya que tener la infomación que se maneja tiene que llegar a nuestros usuarios de la menara mas rapida y eficiente, tal que podamos reducir costos de operación manteniendo la funcionabilidad de la pagina. 

El diseño de nuestro código en conjunto con las tecnologías tales como el stack MERN nos permite implementar fácilmente las 3 aristas de los concerns que dispusimos, partiendo por “Modifiability”, nuestro código es lo suficientemente estructurado y organizado tal que nosotros podemos realizar cambios rápidos a la funcionalidad del programa sin tener mayores inconvenientes, cabe destacar también que el uso de la herramienta “Vite.js” nos permite hacer cambios profundos al programa sin la necesidad de recompilar todo, esto nos ayuda considerablemente en los tiempos de desarrollo. 

En la parte de Avalability, nuestro proyecto logra estar hosteado en una página web (demo.blueytechtrio.site) permitiendo así que nuestros clientes puedan revisar en tiempo real como va avanzando la aplicación. También nuestro código logra implementar varios mecanismos de detección de errores (Como lo son datos incorrectos en un login, formatos no aceptables de imágenes, intentos de acceso a páginas que no le corresponden al usuario, entre otros) mediante los errores por consola o mensajes directos de error. Aunque cabe destacar que solo logra una detección de errores básica y yendo hacia adelante deberíamos establecer un sistema de rollback para operaciones con la base de datos para mantener limpio el ambiente de trabajo. 

Finalmente, el concern de Performance, a lo largo del proyecto esto ha sido un tema de interés para el grupo, ya que contamos con los planes más básicos de los respectivos servicios que implementamos en nuestra solución (Amazon AWS, S3, Route53, MongoDB, etc.), por lo que es de vital importancia poder hacer operaciones optimizadas para evitar tener que empezar a pagar costos de uso que superen las cuotas de los planes gratuitos. También el servidor que nosotros ocupamos en AWS para hostear nuestra página demo fue escogido en la región más cercana a nosotros para mejorar cualquier problema de latencia que exista para la página. Aunque futuramente vamos a implementar una carga de imágenes online usando el servicio Amazon S3 y para realizar aquello tendremos que utilizar algún tipo de compresión de imágenes tales que podamos reducir la cantidad y el uso de banda ancha para poder mostrar las imágenes en pantalla sin sufrir perdidas a la calidad de la imagen o a la satisfacción del cliente 

### Trade-Offs
1. Al enfocarnos en aumentar la comodidad del cliente con nuevas funcionalidades, facilitamos la introducción rápida y constante, lo que nos ayuda a mantener cierta flexibilidad a la hora de requerir nuevas actualizaciones. Sin embargo, esta misma capacidad de hacer modificaciones rápidamente puede llegar a impactar en la estabilidad del sistema si no se tiene un control adecuado de pruebas o si es que los cambios realizados no son validados.  
Para esto, se pueden aumentar las pruebas que validen los cambios de forma que se establezcan límites claros, evitando regresiones en el funcionamiento, además de revisar el código continuamente durante las actualizaciones asegurándonos de que todo siga en funcionamiento.  

2. Como buscamos mantener el sistema en funcionamiento 24/7 deberíamos contar con monitoreo y mecanismos de recuperación, lo cual aumenta el costo y la complejidad. Los recursos que están siendo utilizados en este momento pueden no ser adecuados a largo plazo, lo que podría limitar la disponibilidad del sistema en momentos de alta demanda.  
Con esto en consideración, se deberían establecer políticas de escalabilidad bajo demanda, las que incrementen conforme el sistema lo requiera, por lo que se debe optimizar el uso de recursos de AWS buscando reducir el impacto en costos sin sacrificar la disponibilidad.  

3. En la búsqueda de un sistema que mantenga un buen desempeño, es necesario optimizar operaciones y reducir la latencia de comunicación, lo que al igual que en el punto anterior, puede resultar en un aumento del costo, debido a que se requiere un mayor uso de almacenamiento o procesamiento, especialmente en ciertos casos como la compresión de imágenes. 
Para mitigar este aumento del costo se pueden utilizar técnicas de compresión más eficientes para el almacenamiento, incluyendo un monitoreo constante del ancho de banda. También se pueden considerar prácticas como optimizar la base de datos. 

## Itación de HU's

### Pruebas de Funcionalidad

Se realizaron pruebas en las funciones de login, sign up, y crear paciente, utilizando datos válidos para verificar que el código de estado “201 Created” se retornara correctamente, indicando que la solicitud se procesó exitosamente, y valores inválidos (sintaxis incorrecta o campos incompletos) para asegurar que se devolviera un código de estado “400 Bad Request”, junto con un mensaje de error claro. 

### Resultados de pruebas

Se identificó un problema en la implementación del login. A pesar de que se ingresaban todos los datos correctamente, el sistema respondía con un código de estado 200 OK. Este comportamiento no coincidía con el resultado esperado, por lo que se realizó una modificación en la definición del método de login para corregir esta discrepancia. 

A pesar del problema en el login, los casos de prueba mostraron que las funciones en general están bien encaminadas, demostrando efectividad y eficiencia en su funcionamiento. Se confirmó que el software cumple con las medidas de seguridad necesarias, garantizando la protección de los datos sensibles de los usuarios. 

### Evaluación de la Arquitectura

El sistema debe tener la capacidad para estar operativo y accesible para los usuarios en el momento que necesiten acceder a los servicios que ofrece. En estas circunstancias, es importante que el sistema pueda manejar el aumento del tráfico sin fallos, logrando manejar una mayor carga de trabajo, manteniendo una arquitectura escalable y que permita recuperarse rápidamente de errores o fallos, permitiendo a los usuarios aprovechar las funcionalidades del software. 

Es importante garantizar el rendimiento del sistema para procesar solicitudes y devolver respuestas. Un rendimiento deficiente puede llevar a tiempos de espera prolongados para los usuarios, lo que afecta la experiencia general, por lo que es crucial evitar puntos en el sistema que limiten la capacidad de procesamiento o el rendimiento general. 

### Reevaluación de Codigo en base a las experiencias de pruebas
Todas las cambios realizados al codigo después de las experiencias de prueba se encuentra en [#12](https://github.com/RazorLazor27/BlueyTechTrio/issues/12#issue-2614947351) 

### Modificaciones de artefactos y código correspondiente:
Uno de los puntos que se mencionan en la parte de Avalability es "Transaction auditing and login", viendo esto, decidimos levantar una rama extra de la API dedicada a monitorear y registrar todos los procesos ligados a las conexiones con la base de datos, como lo son los logins logrados y fallados. Esto es el puntapié de un sistema de monitoreo mas complejo que será realizado en las siguientes entregas para tener un control mas preciso sobre todas las interacciones con el sistema.

La solución se encuentra en: [#15](https://github.com/RazorLazor27/BlueyTechTrio/issues/15)