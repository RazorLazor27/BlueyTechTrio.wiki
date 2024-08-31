# Autoevaluación SEMAT 

### StakeHolders 

En nuestro proyecto de visualización de imágenes DICOM, como grupo hemos identificado los siguientes stakeholders: 

-   Radiólogos: Son los usuarios principales de nuestra aplicación, requieren un software avanzado para la interpretación de imágenes DICOM 
    

-   Doctores y médicos: Necesitan contar con el acceso a las imágenes para poder realizar diagnósticos y tomar decisiones clínicas 
    

-   Pacientes: Aseguraremos la privacidad de su información  
    

-   Administradores del Sistema: Encargados de implementación y mantenimiento de la aplicación 
    

-   Reguladores del área de la Salud: Aseguraremos el cumplimiento de normativas de privacidad y seguridad 
    

Evaluación de estado: 

-   Nivel de Madurez: En progreso 
    

-   Justificación: Hemos identificado los principales stakeholders y comprendido sus necesidades en gran medida. Pero de momento seguimos en proceso de implementar mecanismo para una comunicación continua. 
    

Ejemplos y Evidencia: 

-   Falta de reuniones con el encargado del proyecto: La última comunicación que tuvimos con el encargado del proyecto fue el semestre pasado y los requerimientos del proyecto han cambiado desde entonces  
    

-   Documentación: Contamos con la documentación del proyecto anterior y las reuniones pasadas hechas con el encargado del proyecto 
    

Áreas de Mejora:  

-   Identificación de problemas comunicacionales: Necesitamos mejorar la comunicación con el encargado del proyecto y realizaremos reuniones para obtener feedback respecto a nuestro proyecto. 
    

### Requirements 

Para el proyecto hemos de definido los siguientes requerimientos claves ya sean funcionales o no funcionales: 

-   Requisitos Funcionales: Incluyen la capacidad de poder visualizar la imagenes DICOM asociadas a un paciente utilizando diferentes herramientas para anotación como: marcadores, mediciones y notas personalizadas en las imágenes DICOM, la capacidad de ver la lista de pacientes asociadas a un doctor y tener acceso a reportes y detalles asociados al paciente mientras revisa las imágenes 
    

-   Requisitos No Funcionales: Incluyen la seguridad del sistema y del paciente, velocidad de carga de imágenes y la accesibilidad del sistema 
    

Evaluación del estado: 

-   Nivel de madurez: En progreso 
    

-   Justificación: Los requisitos principales están identificados y documentados, pero estamos en proceso del afinamiento de los detalles específicos (como el sistema de pacientes y la visualización de sus imágenes). 
    

Ejemplos y evidencia: 

-   Prototipos de la página: Contamos con una versión inicial de la WebApp que permite navegar entre las diferentes secciones y probar las funcionalidades como la visualización de imágenes locales, navegar la lista de pacientes y modificar a estos. 
    

-   Pruebas de seguridad: Disponemos de ciertas capaz de seguridad como el uso de tokens JWT para autenticación, lo cual asegura que solo usuarios autorizados puedan acceder a la información de los pacientes 
    

Áreas de mejora: 

-   Especificaciones Técnicas: Necesidad de desarrollar especificaciones más detalladas para funcionalidades avanzadas, como el manejo de la metadata DICOM y la integración de sistemas para resguardar esta información. 
    

-   Funciones BD: Estamos explorando el uso de almacenamiento en la nube optimizado para imágenes médicas, como AWS S3 para mejorar la eficiencia de carga 
    

-   Seguridad de usuarios: Estamos diseñando un sistema de roles basado en permisos, donde los administradores tienen acceso completo y los usuarios solo pueden acceder relevante a su rol (como doctores v/s radiólogos) 
    

### Software Systems 

El sistema de software que estamos desarrollando para el visualizador incluye los siguiente componentes clave: 

-   Arquitectura: La aplicación está basada en el uso del lenguaje de programación JavaScript, utilizando el stack MERN (MongoDB, Express, React, Node.js) y está diseñada para ser escalable, con un backend que gestiona la autenticación de usuarios y futuramente la carga y recuperación de imágenes Dicom, y con un frontend que ofrece una interfaz de usuario simple e intuitiva.   
    

-   Componentes Principales: 
    

-   Backend: Gestiona la API RESTful para la comunicación entre el frontend y la base de datos. Incluye controladores para la autenticación de usuarios, manejo de sesiones y operaciones CRUD sobre los datos del paciente 
    

-   Frontend: Desarrollado en React, proporciona las vistas para la lista de pacientes, visualización de imágenes 
    

-   Base de datos: Se utiliza MongoDB para almacenar la información de los pacientes y el registro de los usuarios 
    

-   Seguridad: Implementación de autenticación basada en tokens JWT, cifrado de datos sensibles, y control de acceso 
    

Evaluación de estado: 

-   Nivel de Madurez: En progreso. 
    

-   Justificación: Los componentes claves del sistema están en desarrollo, con el backend y frontend parcialmente implementados. Aunque se ha avanzado considerablemente en la arquitectura y en la implementación de funcionalidades básicas, aún estamos trabajando como equipo en la integración completa de todas las partes. La seguridad y el manejo de datos han sido abordados inicialmente, pero requieren refinamiento y pruebas adicionales. 
    

Ejemplos y Evidencia: 

-   Documentación de API: Existe una descripción de los endpoints de la API, incluyendo métodos, parámetros y ejemplos de uso 
    

-   Código Fuente: Todo el proyecto se encuentra en el repositorio de GitHub donde se puede ver el código del backend y frontend, con módulos ya implementados para la autenticación, manejo de sesiones y la visualización de imágenes. 
    

-   Prototipo Funcional: Una versión en vivo de la WebApp donde se pueden probar las funcionalidades principales, como la visualización de imágenes y la lista de paciente. (para su detalle revisar la carpeta MERN y leer instrucciones) 
    

Área de Mejora  

-   Carga de Datos: Mejorar la eficiencia de la carga de datos dentro del servidos, ya sea para los usuarios y futuramente para las imágenes DICOM 
    

-   Manejo de Errores: Mejorar la gestión de errores y excepciones en toda la aplicación, para asegurar una experiencia de usuario robusta y resiliente 
    

-   Encriptación y Compliance: Asegurar que todos los datos sensibles están cifrados tanto en tránsito como en uso. 
    

### Team 

El equipo responsable del desarrollo de esta aplicación está compuesto por: Nicolás Berenguela, Muryel Constanzo y Laura Leiva. Cada miembro tiene roles y responsabilidades dentro del equipo donde podemos atacar las areas claves como: 

-   Nicolás será el responsable del desarrollo backend, manejo de la base de datos y la seguridad del sistema 
    

-   Muryel será la encargada del desarrollo frontend, incluyendo la implementación de la interfaz de usuario y la integración con el backend. 
    

-   Laura se encarga de la gestión del proyecto, la documentación, y el aseguramiento de la calidad mediante pruebas y revisiones 
    

Evaluación del Estado: 

-   Nivel de madurez: Gestionado 
    

-   Justificación: El equipo ha establecido roles claro y está colaborando de manera efectiva en la mayoría de las áreas del proyecto. Sin embargo, todavía hay oportunidades para mejorar la comunicación y la sincronización de tareas, especialmente en la integración de los diferentes componentes del sistema. La carga de trabajo por ahora está equilibrada, aunque ocasionalmente se presentan desafíos en la coordinación debido a la distribución de las tareas entre los 3, sin contar las limitaciones de horario que esta universidad genera. 
    

Ejemplos y Evidencia: 

-   Reuniones Semanales: El equipo se reúne semanalmente para discutir los progresos y desafíos que se han enfrentado durante la gestión de este proyecto, para luego gestionar las siguientes tareas y resolver cualquier problema que haya surgido 
    

-   Herramientas de Comunicación: Se utilizan herramientas como grupos de Whatsapp y Discord para una comunicación diaria y rápida entre todos los integrantes del proyecto 
    

-   Asignación de Roles y Tareas: Cada integrante tiene tareas asignadas según su especialización, lo que permitirá un avance estable durante la vida de este proyecto 
    

Áreas de Mejora 

-   Alineación de Objetivos: Debido a que no todos los miembros de este grupo fueron parte del equipo original que creo la primera versión de la aplicación, hay que asegurar que todos los participantes están alineados en cuantos a los objetivos de corto y largo plazo del proyecto, también que estos conozcan a profundidad el proyecto y las tecnologías que se están ocupando. 
    

-   Formación de Nuevas Tecnologías: Considerar la opción de capacitar a todos los participantes del equipo en todas las áreas de código presentes en el proyecto, para flexibilizar el proceso de avance de entregas 
    

-   FeedBack regular: Establecer un proceso de feedback continuo donde los miembros puedan compartir sus experiencias y sugerencias para mejorar la dinámica del equipo 
    

### Work 

El trabajo en el desarrollo del visualizador de imágenes DICOM se ha estructurado en varias fases, desde la planificación y diseño hasta la implementación y pruebas. Las tareas se han distribuido de manera que cada miembro del equipo pueda enfocarse en sus áreas de preferencia, lo que lleva a un avance equilibrado del proyecto 

-   Implementación: El desarrollo se divide en dos principales frente: backend y Frontend, con la integración y pruebas lideradas por Laura 
    

-   Pruebas y Validación: El trabajo incluye la realización de pruebas unitarias y de integración para garantizar que las funcionalidades implmentadas cumplen con los requerimientos y funcionan. 
    

Evaluación de estado: 

-   Nivel de maduración: En progreso 
    

-   Justificación: El equipo ha avanzado en la organización e implementación de funcionalidades, con un enfoque alrededor de cumplir los requisitos funcionales del proyecto. Aunque, debido al poco tiempo que llevan los nuevos integrantes del grupo, existen ciertas áreas donde se podría beneficiar una mayor eficiencia y una mejor coordinación. Las tareas importantes como la de los componentes del backend y el frontend están en curso, pero todavía requieren trabajo para alcanzar el siguiente estado de madurez. 
    

Ejemplos y Evidencia: 

-   Progreso en el Desarrollo: La versión original del proyecto ya cumple con los requerimientos mínimos en la parte del backend y el frontend. Por ahora la parte inicial del proyecto ya esta lista. 
    

-   Pruebas Iniciales: Laura ha comenzado a realizar pruebas unitarias en los módulos principales del backend y pruebas de integración para asegurar que la parte del frontend y backend funcionan correctamente. 
    

Áreas de Mejora: 

-   Revisiones de Código: Si bien las personas dentro del proyecto se han distribuido según sus intereses y fuerzas, todavía faltan reuniones donde se pueda mostrar a todo el equipo los componentes de este proyecto para que no comiencen a trabajar teniendo que aprender que hace cada módulo. 
    

-   Documentación de Decisiones: Mejorar la documentación de decisiones importantes que se tomen durante el desarrollo, incluyendo justificaciones y alternativas consideradas, para facilitar la revisión. 
    

-   Lista de Tareas: Falta implementar alguna aplicación como Trello para mantener un tablero donde el equipo pueda hacer seguimiento del progreso y ajustar las prioridades según sea necesario. 
    

### Way of Working 

El equipo realiza una serie de prácticas para gestionar el desarrollo del visualizador de imágenes DICOM. Estas prácticas están diseñadas para facilitar la colaboración, la eficiencia en el desarrollo y por ende la calidad del producto final. 

Reuniones de seguimiento: Se realizan reuniones periódicas para revisar el progreso, discutir problemas y ajustar el plan de trabajo. Para mantener informado al equipo respecto al trabajo realizado. 

Control de versiones: Se utiliza una plataforma de gestión de versiones GitHub para manejar de manera segura el código fuente, facilitando la colaboración y el manejo de cambios. 

Evaluación de estado: 

-   Nivel de Madurez: inicial 
    

-   Justificación: Se han establecido las bases necesarias para comenzar con la gestión del nuevo equipo, pero todavía falta poner en práctica las prácticas de utilizar GitHub de manera correcta o implementar alguna aplicación como Trello para tener un buen entendimiento del progreso del proyecto 
    

Ejemplos y Evidencia: 

-   Repositorio de GitHub: El código se gestiona en un repositorio de GitHub, con pull requests y revisiones de código para asegurar la calidad y consistencia del desarrollo. 
    

-   Reuniones en Discord: Dentro del equipo existen muchos métodos de comunicación donde se pueden elevar quejas, sugerencias o indicaciones, tal que exista una sana convivencia dentro del equipo y así asegurar un consistente plan de trabajo 
    

Áreas de Mejora 

-   Implementación metodología Ágil: Considerar (debido a la cantidad de tiempo disponible) implementar metodología agil dentro del equipo para tener una mejor planificación y mantener un orden dentro de la estructura del equipo 
    

-   Implementar Tablero Trello: Implementar la aplicación de Trello al Workspace para poder trabajar con un flujo de trabajo más claro y conciso. 
    

### Oportunidad 

Aqui nos centraremos en la identificación de áreas en las que le proyecto puede mejorar y crecer. 

Optimización del rendimiento: Mejorar el rendimiento de carga y visualización de imágenes DICOM, en especial para un alto volumen de imágenes. Para esto investigaremos y aplicaremos técnicas de optimización de imagenes, como la compresión o la carga diferida. 

Mejorar la coordinación del equipo: Optimizar la coordinación entre los miembros del equipo para mejorar la integración de componentes y la sincronización de tareas. Esto lo lograremos implementando prácticas de comunicación como lo son reuniones semanales y rápidas para mantener la alineación del equipo. 

Ampliación de la Documentación: Mejorar la comunicación del proyecto para facilitar la compresión y el mantenimiento del sistema. Se logrará mediante la actualización constante de la documentación técnica para incluir detalles más específicos de la arquitectura. 

Estas oportunidades identificadas pueden mejorar significativamente el proyecto, tanto en eficiencia como en calidad. Abordar estas áreas lo antes posible será de vital importancia para asegurar cumplir las fechas de entregas y poder entregar una mayor satisfacción al usuario final

----------------------------------------------------------------------------------------------
# Las 2 Alphas mas prioridad

### Prioridad 1: **WORK**

**Motivo**: La organización y gestión del trabajo son esenciales para el éxito del proyecto, y actualmente, esta área presenta desafíos que podrían afectar significativamente el progreso. Aunque se han establecido algunos procesos y herramientas, la falta de una buena organización está impidiendo que el equipo trabaje de manera óptima. Esto incluye problemas con la coordinación entre los miembros del equipo, la asignación de tareas, y la integración del trabajo realizado en diferentes frentes.

**Impacto**: Si el alpha de WORK no se aborda adecuadamente, es probable que el proyecto experimente retrasos y conflictos en la integración de componentes, lo que podría llevar a una disminución de la calidad del producto final. La falta de una estructura de trabajo clara también puede afectar la moral del equipo y la eficiencia general.

**Acciones Propuestas**:

-   Mejorar la planificación y la asignación de tareas para asegurar que cada miembro del equipo esté enfocado en actividades específicas y de alta prioridad.
-   Incrementar la comunicación y coordinación entre los miembros del equipo para garantizar que todos estén alineados en los objetivos y métodos.
-   Implementar una metodología ágil, con revisiones periódicas del progreso y ajustes necesarios para mantener el proyecto en curso.

### Prioridad 2: **Requirements**

**Motivo**: Los requisitos del proyecto han cambiado drásticamente, lo que presenta un riesgo significativo para el éxito del proyecto. Los cambios en los requerimientos pueden afectar todas las etapas del desarrollo, desde la planificación hasta la implementación y prueba. Actualmente, el equipo está en proceso de ajustar los detalles específicos de los requisitos, lo que significa que hay una necesidad urgente de reevaluar y redefinir las metas del proyecto para alinearlas con los nuevos requisitos.

**Impacto**: Si los nuevos requisitos no se integran de manera efectiva en el plan de trabajo, el equipo corre el riesgo de desarrollar funcionalidades que no se alinean con las expectativas del cliente o usuario final. Esto puede llevar a un producto final que no cumpla con las necesidades, resultando en retrabajo, frustración y potenciales sobrecostos.

**Acciones Propuestas**:

-   Realizar una revisión exhaustiva de los nuevos requisitos para asegurarse de que están completamente comprendidos y documentados.
-   Reajustar la planificación del proyecto para reflejar los cambios en los requisitos, asegurando que todas las tareas y metas estén alineadas con las nuevas expectativas.


Al priorizar **WORK** y **Requirements**, estás enfocándote en aspectos fundamentales que, si se gestionan adecuadamente, permitirán que el proyecto avance de manera más fluida y efectiva, alineándose con las expectativas y entregando un producto de calidad.


# Identificación de Riesgos

**1\. Riesgo: Cambios en los Requerimientos del Proyecto**

-   **Descripción:** Cambios inesperados en los requerimientos del proyecto por parte de los enecargados
-   **Objetivo Afectado:** Desarrollo y planificación.
-   **Impacto:** Alto.
-   **Probabilidad de Ocurrencia:** Alta.
-   **Medidas de Mitigación:**

-   Establecer reuniones periódicas con el encargado del proyecto para revisar los requisitos.
-   Documentar todos los cambios solicitados y actualizar la planificación en consecuencia.

-   **Estado del Riesgo:** Activo y no mitigado.
-   **Exposición:** Alta

**2\. Riesgo: Retrasos en la Integración del Sistema**

-   **Descripción:** Retrasos en la integración de los diferentes componentes del sistema
-   **Objetivo Afectado:** Despliegue en producción.
-   **Impacto:** Alto.
-   **Probabilidad de Ocurrencia:** Media.
-   **Medidas de Mitigación:**

-   Planificar pruebas de integración regulares.
-   Utilizar herramientas de CI/CD (Integración Continua/Despliegue Continuo).

-   **Estado del Riesgo:** Activo y mitigado.
-   **Exposición:** Alta (Alto impacto x Media probabilidad).

**3\. Riesgo: Vulnerabilidades de Seguridad**

-   **Descripción:** Posibilidad de brechas de seguridad en la aplicación que puedan comprometer la información de los pacientes.
-   **Objetivo Afectado:** Seguridad de la información.
-   **Impacto:** Alto.
-   **Probabilidad de Ocurrencia:** Media.
-   **Medidas de Mitigación:**

-   Implementar prácticas de seguridad como cifrado de datos y autenticación JWT.
-   Realizar auditorías de seguridad periódicas.

-   **Estado del Riesgo:** Activo y mitigado.
-   **Exposición:** Alta (Alto impacto x Media probabilidad).

**4\. Riesgo: Baja Performance del Sistema**

-   **Descripción:** El sistema puede no cumplir con los requisitos de rendimiento, como el tiempo de carga de imágenes.
-   **Objetivo Afectado:** Experiencia del usuario.
-   **Impacto:** Medio.
-   **Probabilidad de Ocurrencia:** Alta.
-   **Medidas de Mitigación:**

-   Optimizar el código y la base de datos.
-   Implementar almacenamiento en caché y optimización de la carga de datos.

-   **Estado del Riesgo:** Activo y mitigado.
-   **Exposición:** Alta (Medio impacto x Alta probabilidad).

**5\. Riesgo: Desconocimiento de Nuevas Tecnologías por Parte del Equipo**

-   **Descripción:** Los miembros del equipo pueden no estar familiarizados con las nuevas tecnologías utilizadas en el proyecto
-   **Objetivo Afectado:** Productividad y eficiencia del equipo.
-   **Impacto:** Medio.
-   **Probabilidad de Ocurrencia:** Media.
-   **Medidas de Mitigación:**

-   Organizar talleres de capacitación y aprendizaje.
-   Promover la formación continua y el intercambio de conocimientos entre los miembros del equipo.

-   **Estado del Riesgo:** Activo y mitigado.
-   **Exposición:** Media

-   **Exposición:** Media
