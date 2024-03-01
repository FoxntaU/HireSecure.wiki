# Sección 1: Generalidades Del Proyecto

## 1.1. Descripción del problema y su solución
En el proceso de búsqueda de empleo, los candidatos pueden ser víctimas de fraudes y estafas en diversos canales de comunicación, como email, WhatsApp, redes sociales, SMS, llamadas, notificaciones de aplicaciones y notificaciones del navegador. Los estafadores se hacen pasar por reclutadores legítimos, como Magneto, para engañar a los solicitantes y obtener información personal o dinero de ellos.

Para abordar esta problemática, se propone desarrollar una aplicación que utilice un enfoque de omnicanalidad. La aplicación, llamada Hire Secure, verificará la autenticidad de los canales de comunicación asociados con Magneto y otros reclutadores legítimos. Utilizando tecnologías como JWT para generar códigos de un solo uso y una base de datos de números reportados como estafa, Hire Secure permitirá a los usuarios verificar la identidad de los canales de comunicación de Magneto antes de interactuar con ellos.

Al integrar la verificación en múltiples canales, incluidos email, WhatsApp, redes sociales, SMS, llamadas, notificaciones de aplicaciones y notificaciones del navegador, Hire Secure ofrecerá una solución completa y segura para proteger a los candidatos contra fraudes y estafas en el proceso de búsqueda de empleo. La aplicación aumentará la confianza de los usuarios al ofrecer un canal de validación de contacto fácil y rápido de usar en todos los canales de comunicación relevantes

![Product Vision Board Brainstorm](https://github.com/FoxntaU/HireSecure/assets/140737499/2ce56327-91c7-4d78-b99d-52dc38af184a)

## 1.2 Metodología y prácticas ágiles
Hemos decidido utilizar el modelo de SCRUM, dado su “desarrollo basado en pruebas e integración continua” (Forsgren et al., 2018) puesto que nuestro proyecto requiere una constante integración con los múltiples sistemas que Magneto utiliza como medios de comunicación de sus vacantes para dar así una solución clara y concisa que requiere la empresa al problema presentado con la falta de una clara seguridad al contactar posibles candidatos. La manera en la que será utilizada es en cada sprint integrar el sistema desarrollado a un método de comunicación con los posibles interesados en las vacantes para así, al finalizar con cada sprint tener una retroalimentación de nuestro cliente sobre cómo mejorar en la siguiente integración y entender posibles requerimientos que no se hayan tenido en cuenta en la integración realizada.

## 1.2.1 Personas y roles del proyecto

| Persona | Contacto | Rol |
|-----------|-----------|-----------|
| Luis Miguel Marin| lmarinl1@eafit.edu.co | Product Owner |
| Sebastian Herrera Beleño| sebasbeleno15@gmail.com | Scrum Master |
| Carlos Esteban Villa Jimenez| esteban.villa@hotmail.com | Analista de Pruebas |
| Nicolás José Sánchez Mendoza| nicosm2004@gmail.com | Desarrollador Backend |
| Nicolás Tovar Almanza | ntovara@eafit.edu.co| Desarrollador Frontend |

## 1.3. Público objetivo y contexto
![Diagrama de Context](https://github.com/FoxntaU/HireSecure/assets/140737499/be7e75e9-13cb-4c24-9e29-40114360a5b8)



## 1.4. Descripción del proceso de interacción 
[Realicen un diagrama de flujo, user journey, diagrama de casos de uso (UML) y demás diagramas UML y el esquema preconceptual para detallar las interacciones que realiza cada tipo de usuario con el sistema que se construirá. Recuerde tener en cuenta los diferentes tipos de usuarios (por ejemplo: el estudiante/empleado no tiene el mismo flujo de actividades que tendrá el administrador).
Resuelva preguntas como: ¿cuál es el paso a paso desde que el usuario comienza la interacción con el sistema hasta que la finaliza? Estos también son llamados escenarios de uso de la aplicación. Para este primer ejercicio puede pensar en los más comunes].

## 1.5. Glosario de Términos
- Plataforma de empleo: Un servicio en línea diseñado para conectar a empresas y empleadores con personas que buscan empleo, estas plataformas ofrecen una amplia gama de herramientas y funciones para facilitar la búsqueda y aplicación de empleo, como la publicación de ofertas laborales, la creación de perfiles profesionales, la comunicación entre empleadores y candidatos, y la gestión de procesos de contratación.
- Empleador: Persona u organización que contrata a trabajadores para realizar un trabajo a cambio de un salario u otra forma de compensación.
- Candidato: Persona que busca empleo y se postula para ocupar un puesto de trabajo en una organización.
- Entidad empleadora: Organización que contrata los servicios de una empresa externa para realizar determinadas tareas o servicios en su nombre.
- Medios de comunicación: Canales o plataformas a través de los cuales se transmiten mensajes e información, como correo electrónico, WhatsApp, redes sociales, SMS, llamadas, notificaciones de aplicaciones y notificaciones del navegador.
- Post: Publicación o mensaje en una red social, foro u otra plataforma en línea.
- Fraude: Engaño realizado con la intención de obtener un beneficio ilícito o perjudicar a otra persona u organización.
- Estafador: Persona que comete fraudes o engaños para obtener beneficios ilícitos, normalmente mediante el uso de engaños o artimañas.
- Reportes: Documentos o informes que contienen información detallada sobre un tema específico, como incidentes de fraude o actividades sospechosas.
- Seguridad: Conjunto de medidas y acciones destinadas a proteger la información y los sistemas de una organización contra accesos no autorizados, daños o fraudes.
- Verificación: Acción de confirmar la autenticidad o validez de algo, como la verificación de la identidad de un reclutador legítimo en el proceso de contratación.

# Sección 2: Determinación De Necesidades

## 2.1. Recolección de información

| Encuentro |Sesión # 001, Fecha: 15/02/2024 |
|-----------|-----------|
| Descripción de la técnica usada| Entrevista |
| Evidencias de realización de la sesión| https://shorturl.at/dBRYZ |
| Participantes de la sesión| Luis Miguel Marin, Nicolás Tovar Almanza y Sebastian Herrera Beleño |
| Temas tratados| Se llevó a cabo una entrevista con Luis Miguel para comprender en detalle la problemática que enfrenta en el proceso de contratación de personal. Durante la entrevista, Luis Miguel describió los problemas actuales, incluidos los casos de fraude, las dificultades para verificar la autenticidad de la información proporcionada a los candidatos y los impactos negativos en la reputación de la empresa. También destacó la necesidad de una solución que garantice la veracidad de la información y reduzca el riesgo de fraudes. La entrevista proporcionó información valiosa que será utilizada para el diseño de la solución propuesta.|
| Conflictos presentados |  Durante la entrevista, surgió un conflicto en cuanto a la importancia de cada uno de los canales de comunicación de los candidatos. Mientras que algunos candidatos preferían utilizar plataformas de mensajería instantánea para comunicarse de manera más rápida y directa, otros consideraban que el correo electrónico era más adecuado para comunicaciones formales y documentación relevante. Este conflicto refleja la diversidad de preferencias entre los candidatos y destaca la necesidad de una solución que pueda gestionar eficazmente múltiples canales de comunicación.| 
| Conclusiones de la sesión | Se acordó comenzar a buscar posibles soluciones al problema identificado, centrándose en garantizar la veracidad de la información y reducir el riesgo de fraudes en el proceso de contratación. Se estableció la importancia de considerar las preferencias de comunicación de los candidatos en el diseño de la solución. |
| Información recopilada | Durante la sesión se indagó y se conoció que los canales de comunicación utilizados por los candidatos son los siguientes: Email, Whatsapp, Redes sociales, SMS, Llamadas, Notificaciones de aplicación y Notificaciones del navegador. Estos canales representan diversas formas en las que los candidatos pueden interactuar durante el proceso de contratación. ademas de la importancia, como poder empezar a indagar posibles soluciones |


| Encuentro |Sesión # 002, Fecha: 19/02/2024 |
|-----------|-----------|
| Descripción de la técnica usada| Llamada grupal |
| Evidencias de realización de la sesión| ![image](https://github.com/FoxntaU/HireSecure/assets/140737499/c782b700-d4f9-4302-b09b-189da9c95bb5)  |
| Participantes de la sesión| Sebastian Herrera Beleño, Carlos Esteban Villa Jimenez, Nicolás Tovar Almanza y Nicolás José Sánchez Mendoza  |
| Temas tratados| Se analizaron las opciones de GitHub y Azure DevOps en términos de facilidad de uso, integración con herramientas existentes, capacidad de seguimiento de problemas y colaboración en equipo. |
| Conflictos presentados | Mientras que algunos miembros del equipo preferían Azure DevOps por su integración con otras herramientas de Microsoft y su integración con Azure, otros preferían GitHub debido a su amplia adopción en la industria y su facilidad de uso. | 
| Conclusiones de la sesión |  El equipo llegó a la conclusión de utilizar GitHub como plataforma principal para alojar el proyecto y la documentación. Se decidió que GitHub ofrecía una mayor flexibilidad y facilidad de integración con las herramientas existentes del equipo. | 
| Información recopilada | Se acordó recopilar los correos electrónicos de los miembros del equipo para proceder con la creación del proyecto en GitHub y establecer las configuraciones necesarias para comenzar a trabajar en la plataforma. | 

| Encuentro |Sesión # 003, Fecha: 21/02/2024 |
|-----------|-----------|
| Descripción de la técnica usada| Llamada grupal |
| Evidencias de realización de la sesión|   |
| Participantes de la sesión| Sebastian Herrera Beleño, Carlos Esteban Villa Jimenez, Nicolás Tovar Almanza y Nicolás José Sánchez Mendoza  |
| Temas tratados| Definición de la estructura y metodología para la creación del User Story Mapping, incluyendo la identificación de roles de usuario, acciones clave y objetivos del sistema. Se discutieron las herramientas a utilizar para la elaboración del mapa de historias de usuario. |
| Conflictos presentados | Durante la sesión surgieron discrepancias en la definición de las épicas, usuarios de la problemática, actividades y tareas que formarían parte del User Story Mapping. Se generó un debate constructivo para llegar a un consenso sobre estos aspectos. | 
| Conclusiones de la sesión |  Se acordó utilizar una herramienta de diagramación en línea para crear el User Story Mapping, con la participación activa de todos los miembros del equipo. Se asignaron responsabilidades para la elaboración inicial del mapa y se estableció un plazo para su revisión y ajuste.| 
| Información recopilada | Se recopilaron las ideas principales y los requisitos iniciales para la creación del User Story Mapping, así como las preferencias de herramientas y metodologías por parte de los miembros del equipo. | 

| Encuentro |Sesión # 004, Fecha: 21/02/2024 |
|-----------|-----------|
| Descripción de la técnica usada| Llamada grupal |
| Evidencias de realización de la sesión|   |
| Participantes de la sesión| Sebastian Herrera Beleño, Carlos Esteban Villa Jimenez, Nicolás Tovar Almanza y Nicolás José Sánchez Mendoza  |
| Temas tratados| Creación y refinamiento de las historias de usuario basadas en el User Story Mapping previamente elaborado. Se discutieron los criterios de aceptación, prioridades y dependencias entre las historias de usuario. |
| Conflictos presentados | Se generaron discusiones en torno a la priorización de las historias de usuario y los criterios de aceptación de cada una. Hubo diferentes puntos de vista sobre la importancia relativa de cada historia y cómo se alineaban con los objetivos del proyecto. | 
| Conclusiones de la sesión |  Se definieron las historias de usuario principales que formarán parte del backlog inicial del proyecto, junto con sus criterios de aceptación. Se estableció un orden de prioridad basado en la importancia y la complejidad de cada historia.| 
| Información recopilada | Se recopilaron las historias de usuario elaboradas durante la sesión, así como los criterios de aceptación y las notas adicionales de cada una. Se acordó realizar la completitud del backlog en GitHub. | 

| Encuentro |Sesión # 005, Fecha: 21/02/2024 |
|-----------|-----------|
| Descripción de la técnica usada| Chat grupal |
| Evidencias de realización de la sesión|  ![image](https://github.com/FoxntaU/HireSecure/assets/140737499/fb9613cf-cbbb-46c5-83c7-0b36f48b043c) |
| Participantes de la sesión| Sebastian Herrera Beleño, Carlos Esteban Villa Jimenez, Nicolás Tovar Almanza y Nicolás José Sánchez Mendoza  |
| Temas tratados| Revisión de los puntos faltantes del sprint actual, identificación de tareas pendientes, asignación de responsabilidades y estimación de tiempos para la finalización de las tareas restantes. |
| Conflictos presentados | Se identificaron varios puntos que aún no se habían completado, especialmente en lo que respecta a la documentación faltante. Esto incluye ejemplos de aplicaciones actuales, diagramas UML y prototipos que son necesarios para completar el sprint. El objetivo era asignar estas tareas específicas a los participantes del equipo, asegurando que cada uno tenga una tarea clara y definida para avanzar en la finalización del sprint. | 
| Conclusiones de la sesión |  La asignacion de tareas es importante para lograr hacer un entregable sin faltantes y dar cumplimiento a los estandares pedidos en el sprint | 
| Información recopilada | Estimacion de fechas para cada tarea faltante con una fecha para la revision final del sprint | 

## 2.2. Exploración de antecedentes y aplicaciones similares

- **[ScamDoc:](https://es.scamdoc.com)**

  ![image](https://github.com/FoxntaU/HireSecure/assets/88642727/bc6e62c3-42ec-4413-b12f-a2a71a0adf63)

  ScamDoc es un servicio que evalua el nivel de confianza de una identidad digital, uno de sus usos es detectar una direccion de correo fraudulenta. ScamDoc usa un servicio llamado ScamPredictor, un algoritmo basado en tecnicas de inteligencia artificial de clasificacion.

  A diferencia de HireSecure, este servicio analiza partes publicas de este correo para hacer su prediccion, no cuenta con información adicional como información verificada del autor o un codigo seguro que evite impersonar un correo legitimo y está limitado a correos electronicos.

- **[Ministerio del trabajo:](https://www.mintrabajo.gov.co/ofertas-fraudulentas)**

![image](https://github.com/FoxntaU/HireSecure/assets/140737499/e2d4996b-0398-403e-87c1-1c533fc8ff54)

  Ministerio del trabajo es una empresa gubernamental colombiana que busca generar empleos de calidad -con derechos a la protección social-, esto por supuesto incluye el reporte y la accion contra oportunidades laborales fraudulentas.

  A diferencia de HireSecure, al ser una entidad para casos generales, no tiene acceso directo a información relevante al caso, por lo que la toma de alguna accion puede ser tardía, en nuestro servicio, al estar afiliado con multiples empresas colombianas, podemos acceder y verificar la información necesaria para procesar el caso de forma rapida para así evitar más victimas, a demas de facilitar la verificación por parte del usuario para evitar que caigan victimas en primer lugar.

- **[QRCodeMonkey:](https://www.qrcode-monkey.com)**

  ![image](https://github.com/FoxntaU/HireSecure/assets/88642727/dd56a5e2-0722-4dd4-9762-67616192ced6)

  QRCode Monkey es un generador de codigos QR usado para generar codigos unicos que permiten la redireccion a contenido en paginas externas.

  A diferencia de HireSecure, este servicio está limitado a codigos QR que requieren la pocesion de un dispositivo con scanner, a demás no en todos los dispositivos se puede revisar el URL al que redirige lo cual añade otro metodo de posible fraude, en nuestro servicio, los codigos tienen el dominio verificado de nuestra plataforma visible en todo momento


# Sección 3: Visión De Producto, User Story Mapping Y Backlog De Producto

## 3.1. Visión de producto y User Story mapping 

![image](https://github.com/FoxntaU/HireSecure/assets/140737499/0a92bfa4-24d3-44e0-8fe3-c74efae89afe)

![image](https://github.com/FoxntaU/HireSecure/assets/140737499/2edcebe4-f770-464b-9e7a-58bd03295933)

![image](https://github.com/FoxntaU/HireSecure/assets/140737499/37f993df-5874-4a78-945e-20e3ecd1b1d4)
 

## 3.2. Backlog de producto 

En el siguiente enlace https://github.com/users/FoxntaU/projects/1 se encuentra el backlog del producto, en donde estan ordenadas todas las historias de usuario por cada sprint y tareas que describen las funcionalidades y requisitos del producto que se está desarrollando. Este backlog incluye detalles como la descripción de cada historia de usuario, los criterios de aceptación, la prioridad y la estimación de esfuerzo.

Se puede ver visualmente el progreso y la planificación del proyecto. Este tablero muestra las historias de usuario y tareas en diferentes columnas según su estado (por hacer, en progreso, y completado), lo que facilita el seguimiento y la gestión del proyecto. 

![image](https://github.com/FoxntaU/HireSecure/assets/140737499/09e2debc-3739-4b97-8d7c-fae9042cbca7)
![image](https://github.com/FoxntaU/HireSecure/assets/140737499/cd56b11d-ac8c-405c-b556-575e92e9ca40)



# Sección 4: Sprint Backlog 

[Detalle las historias de usuario indicando sus condiciones de aceptación, el responsable dentro del equipo de desarrollo, las tareas puntuales que debe realizar para cumplir con cada historia de usuario. Adjunte una captura de pantalla del tablero trabajado, y también incluya el enlace para poder acceder a dicho tablero].

[Al interior de cada historia de usuario del sprint se debe completar las condiciones de aceptación, los responsables, las fechas, etc. Condición de aceptación (Ejemplo): en caso de que el usuario no ingrese la información en un campo obligatorio, el sistema debe generar una alerta “Favor ingresar información válida en los campos obligatorios”, luego el usuario acepta el mensaje y en el formulario deben permanecer los datos previamente ingresados, resaltando con color rojo el primer campo obligatorio que está pendiente por llenar, y ubicándolo sobre este.]

# Sección 5: Prototipos Iniciales

[Comiencen con el diseño de pantallas para atender el flujo del proceso indicado en secciones anteriores. Por cada actividad identificada en el diagrama de procesos, presenten la pantalla que apoyaría esta actividad. Por ejemplo: si el usuario debe registrarse la primera vez que ingresa al sistema, presente la pantalla de registro. Si luego el usuario debe reportar el ingreso, entonces muestre la pantalla para reportar el ingreso. Es posible usar herramientas para diseño de prototipos o mockups, como balsamiq].

# Sección 6: Diagramas

## Esquema Preconceptual

![Esquema Preconceptual](https://github.com/FoxntaU/HireSecure/assets/140737499/cb71c79d-143e-4351-921e-bab740dbb991)

## Diagrama De Clases

![digrama de clases](https://github.com/FoxntaU/HireSecure/assets/140737499/4e3cbbe0-79c5-443f-8e19-0a4e417c79de)
