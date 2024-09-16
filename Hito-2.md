# Historias de Usuario 

### HU1: Carga de Múltiples Imágenes Locales

Como radiólogo, quiero poder cargar múltiples imágenes DICOM desde mi dispositivo local para visualizar y analizar varios estudios de pacientes de manera eficiente. 

** Criterios de aceptación:** 

1.  Dado que estoy en la interfaz de carga, cuando selecciono múltiples archivos DICOM locales, entonces el sistema debe cargar todas las imágenes seleccionadas. 
    

2.  Dado que he cargado múltiples imágenes, cuando navego entre ellas, entonces debo poder cambiar de una imagen a otra sin problemas. 
    

### HU2: Vistas Personalizadas por Rol 

Como administrador del sistema, quiero poder definir vistas específicas según los roles de usuario para asegurar que cada tipo de usuario tenga acceso solo a las funcionalidades relevantes para su trabajo. 

** Criterios de aceptación: **

3.  Dado que estoy configurando los permisos de usuario, cuando asigno un rol específico, entonces el sistema debe aplicar automáticamente la vista correspondiente a ese rol. 
    

4.  Dado que un usuario ha iniciado sesión, cuando accede a la plataforma, entonces solo debe ver las opciones y funcionalidades correspondientes a su rol asignado. 
    

### HU3: Consistencia de Sesión de Usuario 

Como usuario del sistema, quiero que mi sesión se mantenga consistente y segura para poder trabajar sin interrupciones y proteger la información confidencial. 

** Criterios de aceptación: **

5.  Dado que he iniciado sesión, cuando estoy inactivo por un período prolongado, entonces el sistema debe cerrar mi sesión automáticamente por seguridad. 
    

6.  Dado que estoy trabajando en el sistema, cuando navego entre diferentes secciones, entonces mi sesión debe mantenerse activa y consistente. 
    

### HU4: Lectura de Informes en Imágenes de Pacientes 

Como médico, quiero poder leer los informes asociados a las imágenes DICOM de un paciente para tener un contexto completo del estudio sin necesidad de cambiar de plataforma. 

**Criterios de aceptación: ** 

7.  Dado que estoy visualizando la imagen DICOM de un paciente, cuando selecciono la opción de ver informe, entonces el sistema debe mostrar el informe asociado a esa imagen. 
    

8.  Dado que estoy leyendo un informe, cuando necesito volver a la imagen, entonces debo poder hacerlo fácilmente sin perder mi lugar en el informe. 
    

### HU5: Funcionalidad de Zoom en Visualización de Imágenes 

Como radiólogo, quiero poder hacer zoom en las imágenes DICOM para examinar detalles específicos con mayor precisión. 

**Criterios de aceptación: ** 

9.  Dado que estoy viendo una imagen DICOM, cuando uso los controles de zoom, entonces la imagen debe ampliarse o reducirse de manera fluida. 
    

10.  Dado que he hecho zoom en una imagen, cuando me desplazo por ella, entonces debo poder navegar por todas las áreas de la imagen ampliada sin perder calidad.