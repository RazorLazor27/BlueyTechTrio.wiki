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
blablabla aqui va lo de la constanzo

## Itación de HU's

### Reevaluación de Codigo en base a las experiencias de pruebas
Aqui va lo de la Laur

### Modificaciones de artefactos y codigo correspondiente:
Aqui va lo que debería hacer el Nico y el Roberto