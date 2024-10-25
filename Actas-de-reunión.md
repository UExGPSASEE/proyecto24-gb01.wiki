## Encuentro presencial: 24 de septiembre de 2024
* Se decide que la metodología a utilizar será SCRUM por mayoría absoluta.
* Tiempo empleado: 5 minutos.
## Miércoles 25 de septiembre de 2024
### Reunión virtual: 9:00
* Se establecen las pautas del acuerdo inicial (consultar en la Wiki de GitHub).
* Se asignan los roles (consultar en la Wiki).
* Se decide que el más joven será el secretario del equipo.
* Nombre del proyecto: Mediflix.


Tiempo empleado: De 9:00 a 10:34 (1 hora y 34 minutos).
### Laboratorio presencial (ASEE): 15:30
* Lluvia de ideas para la definición de requisitos y la arquitectura de Mediflix.
* Conceptos principales: contenido multimedia (películas, series y tráileres), usuarios, actores, directores, suscripciones, valoraciones, comentarios, etc.

Planificación de la arquitectura y modelo de datos. Asignación de tareas para la próxima reunión (viernes).
* Sergio diseñará el modelo de datos.
* Pablo rellenará una tabla de requisitos.
* Daniel realizará el diagrama de casos de uso.
* Sara comenzará la documentación.

## Jueves 26 de septiembre de 2024. Encuentro presencial
Se decide el nombre: Mediflí por acuerdo entre partes.

## Viernes 27 de septiembre de 2024. Reunión virtual
Tiempo empleado: De 12:34 a 13:48
Temas tratados:
* Valoración (5 valores con comentarios opcionales).
* Registro gratis y suscripción opcional (varios niveles de suscripción).
* Participante de contenido: intérprete, director, guionista.
* Perfiles de usuario (4 máximo por cuenta).
* Requisitos de seguridad.


Se establecen tareas para el lunes tareas
## Decisiones fin de semana: 28 y 29 de septiembre de 2024
Decisiones del sábado:
* Cuatro perfiles por cuenta, con o sin suscripción
* Cambiados los requisitos "Ver pestaña de..." a General en vez de Gestor


Decisión del domingo: los requisitos tendrán prioridad cuantitativa: del 1 (mínimo) al 10 (máximo).
## Lunes 30 de septiembre de 2024
### Reunión virtual
* Revisados requisitos/casos de uso.
* Revisado modelo E/R.


Tiempo empleado: De 9:00 a 10:30.
###Laboratorio presencial (GPS): 17:30
Pablo falta al laboratorio por enfermedad.
* Clasificados requisitos como épicos o como historias.
* Definidas historias de usuario.

## Miércoles 2 de octubre de 2024
### Reunión virtual: 9:00
* Revisados casos de uso.
* Revisado diagrama de clases.
* Revisados requisitos y planteada organización de esta semana.
* Añadidas historias de usuario a los requisitos.
* Se han planificado los horarios de disponibilidad de los integrantes.
* Se han planificado los dos primeros sprints.
* Se ha planificado el tiempo requerido para cada tarea.


Tiempo empleado: De 9:00 a 10:37.
### Laboratorio presencial (ASEE): 15:30
Pablo falta al laboratorio por enfermedad.


Se dividen las clases del modelo de datos en **Componentes**:
* Contenidos
* Categorías
* Personajes
* Larga duración (películas, capítulos, temporadas y series)
* Corta duración (tráileres)
* Participantes (actores, directores, guionistas)


Visualización:
* Idioma
* Valoración
* Visualización (Histórico)


Usuario:
* Perfil de usuario
* Suscripción
* Tarjeta de crédito
* Ver más tarde
* Seguir viendo
* Favoritos
* Visto (Historial)
## Viernes 4 de octubre de 2024. Reunión virtual
Resumen del daily SCRUM:
* Se comenzó con la especificación de la API, abarcando el componente Usuario.
* Se repasó el contenido de teoría y práctica.
* Se mejoró el esquema UML y el resto de diagramas.
* Se redactaró la resolución de conflictos.
* Se avanzó con ProjectLibre.

## Lunes 7 de octubre de 2024
### Reunión virtual: 9:00
* Se revisaron los casos de uso.
* Se especificó la API a partir del diagrama de clases, sobre todo usuario, perfil de usuario y tarjeta de crédito + endpoints.
* Se revisó la documentación y se documentaron algunos conflictos.
* Se siguió avanzando con ProjectLibre, pero faltaba revisión por parte del profesorado.


Se terminó la reunión en una hora, ya que hacía falta esperar a la clase de laboratorio para seguir avanzando.
### Laboratorio presencial (GPS): 17:30
Se revisaron los proyectos de ProjectLibre junto al docente. El diagrama de Gantt estaba mal enfocado, por lo que se tuvo que rehacer la planificación durante el laboratorio.


La planificación propuesta contaba con **excesiva granularidad**, lo que se parecía más a UP (Proceso Unificado) que a SCRUM debido al desarrollo en cascada.


## Martes 8 de octubre de 2024. Primera entrega de GPS
Se terminó de realizar la planificación de ProjectLibre. Fue vista por los docentes y dieron su visto bueno, al menos sin entrar en detalles.

Se realiza la primera entrega de GPS. Resultado: 5.0.

## Miércoles 9 de octubre de 2024
No se realizó la reunión virtual para compensar el sobreesfuerzo realizado para llegar a la entrega del día anterior, debido al corto plazo de tiempo entre la revisión del lunes y la entrega del martes.

### Laboratorio presencial (ASEE): 15:30
* Revisado el diagrama de componentes junto al docente.
* * Renombrado el componente de «Visualización» a «Estadísticas»
* * Añadido el idioma a los componentes de «Contenidos» y «Usuario»
* * Añadidas relaciones faltantes entre los componentes de Contenidos/Usuario (Listas) y Estadísticas/Usuario (Obtiene información).


* Se deciden las tecnologías a utilizar durante el desarrollo:
* * Frontend: React
* * Backend: Spring Boot


* Se continúa con la definición de las API en OpenAPI utilizando Swagger.
## Viernes 11 de octubre de 2024. Reunión virtual
* Se decide que no se puedan eliminar visualizaciones de las estadísticas, aunque el usuario pueda eliminar su historial.
* Se discute la utilización de una API externa para nacionalidades de los participantes y usuaios. Se decide no incrementar la complejidad en este punto del proyecto. Si en algún momento el equipo aprendiese a conectar con API externas en clase, se replanteará este debate.
* Se eliminan del diagrama de clase las relaciones entre personajes/participantes y temporadas, porque ya está en contenido.

## Lunes 14 de octubre de 2024
### Reunión virtual: 9:00
* Discusión sobre vinculación entre API. Se decide hacer referencia a una API a través de un enlace. No se copia directamente el schema de otra API, ya que supondría una dependencia innecesaria.
* Duda sobre si es necesario incluir una API externa en Contenido. «Contenido» siempre ofrece sus datos, pero no necesita información de otras API, por lo que no le hace falta.
* Se habla de la posibilidad de hacer uno de los microservicios en Python y el resto en Java. Se planteará más adelante, dependiendo del ritmo del proyecto.

### Laboratorio presencial (GPS): 17:30
* Se realiza la primera entrega de ASEE.
* Se pasan todos los requisitos de ProjectLibre a Jira.


Para la transición, se ven los requisitos épicos de ProjectLibre (doce en total) y se asignan tres a cada miembro del equipo.

## Miércoles 16 de octubre de 2024

### Reunión virtual: 9:00
Se modificó el horario de trabajo entre los sprints. Se organizó el calendario desde cero para asegurar que las tareas no sobrecargaban a ningún miembro del equipo.


Se genera código a partir de las definiciones de las API con Swagger.
### Laboratorio presencial (ASEE): 15:30
Sergio no puede asistir al laboratorio por coincidencia con otra actividad.


Se habló sobre trabajar con las siguientes tecnologías en cada microservicio:
* Contenido: Java + PostgreSQL
* Estadísticas: Python + MongoDB
* Usuarios: Java + Oracle


Se decide utilizar únicamente Oracle y MongoDB como bases de datos, descartando PostgreSQL.

## Viernes 18 de octubre de 2024. Reunión virtual
Se revisa Jira. Individualmente se está trabajando con la implementación de las API.
## Lunes 21 de octubre de 2024
* Sergio avanza con la API de usuarios (JPA). Se continúa con Jira:
* * Daniel añade descripciones y asocia HU a Sprints
* * Pablo añade descripciones y añade etiquetas
* * Sara vincula incidencias y organiza el cronograma
* * Se ajusta el calendario: 3.3, 3.6, 6.1 y 6.5 modificados
* * Se añaden colores a Jira (distintos por épica)

## Martes 22 de octubre de 2024
Se invitaron a los profesores al proyecto de Jira.


Se preguntó por el uso de JPA y las clases @Entity asociadas.
## Miércoles 23 de octubre de 2024
### Reunión virtual: 9:00
Se decide quedar por separado cada tabla de los contenidos. Es decir, puede haber película 1, serie 1 y tráiler 1.


Decisión: añadir usuario (y no solo el perfil) en las estadísticas, porque los perfiles son muy cambiantes (se pueden añadir y borrar con más facilidad).

### Tutoría para revisar la práctica 1 de GPS
Se revisan los fallos. El docente comprueba la planificación rehecha y comenta los fallos de la primera entrega:
* Sobresfuerzo.
* Partes de anexos que debían haber sido detalladas en el cuerpo de la documentación.
* Flujos de trabajo no definidos.

### Laboratorio presencial (ASEE): 15:30
Se hacen las primeras pruebas de conexión entre API y BD.

## Viernes 25 de octubre de 2024. Reunión virtual
Sergio no puede asistir. Sara llega tarde.


Se actualiza la Wiki de GitHub. Se añaden las actas de reuniones y más documentación a la Wiki.


Se realiza la segunda entrega de GPS.