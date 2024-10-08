En esta entrega se explica la herramienta utilizada (ProjectLibre) y las decisiones tomadas durante la planificación.

## ProjectLibre
### Elección de la herramienta

ProjectLibre es una herramienta software de administración de proyectos de código abierto con una interfaz intuitiva que ofrece funcionalidades completas respecto a la gestión de proyectos software.

* El equipo de desarrollo escogió utilizar esta herramienta frente a otras opciones como Open Project o Microsoft Project debido a los siguientes motivos:
* ProjectLibre es de código abierto y gratuito, por lo que cualquier miembro del equipo puede acceder a la herramienta y hacer uso de ella sin pagar costes adicionales.
* ProjectLibre es compatible con Microsoft Project, permitiendo exportar las planificaciones que el equipo de desarrollo haya realizado y que el profesorado pueda usar tanto la herramienta de acceso gratuito o de pago para realizar las correcciones.
* ProjectLibre cuenta con una interfaz simple que permite planificar el proyecto de forma rápida, una vez que has aprendido a controlar la herramienta.

### Problemas durante la planificación
 
El equipo de desarrollo ha tenido varios problemas a la hora de interpretar los elementos que conforman una planificación y el aprendizaje sobre la herramienta, entre los cuales están:

* **Curva de aprendizaje inicial**: ProjectLibre es una herramienta que cuenta con una interfaz simple y, en ocasiones, puede resultar intuitiva. Se resalta «en ocasiones». Sin embargo, para aquellas personas que no estén familiarizadas con la herramienta, puede resultar dificultoso conocer todas las funciones que ofrece junto a los detalles que deben cuidarse. Este hecho ha provocado el atraso en el desarrollo de la planificación del proyecto.

* **Ciertos atajos de teclado no disponibles**: ProjectLibre carece de ciertos atajos de teclado que dificultan el desarrollo ágil de la planificación, como la posibilidad de copiar y pegar varios elementos específicos a la vez (a veces no se copian o se seleccionan elementos de más).

* **Restructuración de la planificación**: El equipo de desarrollo tuvo problemas a la hora de llevar a cabo una planificación según el modelo de proceso de desarrollo SCRUM. Esto se debe a la excesiva granularidad con las que contaban las tareas que se habían planteado en la planificación y la organización más parecida a UP (Proceso Unificado) que a SCRUM debido al desarrollo en cascada.

* **Desarrollo de épicas e historias de usuarios**: El equipo de desarrollo tuvo dificultades a la hora de interpretar las diferencias entre épicas, historia de usuarios y requisitos. Esto es debido a la captura de requisitos y su granularidad: las tareas asociadas a cada épica no se correspondían con historias de usuario. Por suerte, se logró solucionar durante la sesión de  laboratorio, durante la cual se tuvo que reescribir la mayor parte de historias de usuarios y agruparlas por otras épicas que las pudiesen relacionar mejor.

## Recursos y tareas
En la planificación, se incluyó a cada miembro del equipo como un recurso de trabajo con sus respectivos salarios, como se ve en la tabla 1. 
Se definió un calendario personalizado, llamado Mediflí, que se ajusta mejor al horario de los miembros del equipo. De esta forma, se evita utilizar el calendario estándar de ProjectLibre y la planificación es más realista. Se han creado dos proyectos de ProjectLibre, cada uno con un enfoque distinto:
* **GB01_Mediflí_EP.pod**, donde las tareas están organizadas por épicas.
* **GB01_Mediflí_SPRINT.pod**, donde las tareas están organizadas por sprints.

### Distribución de tareas
Las tareas se han distribuido de manera equitativa, de acuerdo a las capacidades y preferencias de cada miembro del equipo. Aun así, se pueden observar que los roles de Product Owner y SCRUM Master tienen menos carga de trabajo que los desarrolladores en los últimos sprints. Esto se debe a que se centran en la planificación y gestión de proyecto, mientras que los desarrolladores se enfocan en la implementación del sistema y sus componentes. Es verdad que todos los miembros son partícipes durante toda la planificación al ser SCRUM, aunque los desarrolladores tienen menos peso.

Al observar el histograma, se puede apreciar que no se se aprovecha la capacidad del equipo en su totalidad. De esta forma, se intenta dejar parte del horario disponible en caso de que surjan imprevistos o posibles retrasos en la realización de tareas o entregas.

Este aspecto debe contemplarse en la planificación, por lo que el porcentaje de la capacidad de equipo en la ejecución de las tareas se ve afectado por esta decisión. De esta manera, se limita el porcentaje de esfuerzo en las tareas de sprint para facilitar la capacidad de adaptación frente a posibles incidencias.

Además, que no se llene al completo la capacidad del equipo permite que haya más flexibilidad para reorganizar tareas.

## Métricas de éxito
El equipo de desarrollo considera como métrica de éxito:
* El correcto funcionamiento de la historia de usuario a implementar. Esto incluye:
* * Eficacia de la implementación.
* * Testeo de la implementación.
* * Corrección de errores.
* Completar todas las tareas asignadas a una épica.
 
Hay que tener en cuenta que no todas las épicas se completan en un mismo sprint, ya que a veces la complejidad de algunas tareas obliga a retrasar su implementación y, por tanto, a retrasar la finalización de la épica.

## Resolución de conflictos
### Nombre y logotipo del producto
El gran debate: escoger el nombre y logo comercial que se le atribuiría al producto a desarrollar en la asignatura. Entre los nombres seleccionados se destacan Medflix y Mediflix. 

Tras varios Daily SCRUM, se acordó un compromiso entre ambos bandos que el nombre por el que se conocería al producto sería Mediflí, manteniendo la inspiración en el contenido multimedia que se distribuye y en la plataforma Netflix, pero otorgándole un toque más castellano. Una vez seleccionado el nombre, el logo se pudo diseñar acorde a lo seleccionado.
## Modelo de proceso de desarrollo: SCRUM o UP
Las dos posibles opciones para el proceso de desarrollo de Mediflí eran SCRUM y UP.

Después de una reunión, se realizó un acuerdo entre los miembros del equipo para utilizar SCRUM como modelo de proceso debido a la adaptabilidad que proporciona y el margen que proporciona en caso de sufrir algún retraso en las posteriores entregas.
### Perfiles de cuenta
El debate acerca del número de perfiles que un usuario podría tener activos según el tipo de suscripción que este pagase.
Entre las posibles soluciones, se contemplaba que el usuario tuviese un número fijo de perfiles o variar el número dependiendo de la suscripción del usuario.

El problema se discutió y se llegó a la conclusión de que el usuario, independientemente del tipo de suscripción que tuviese, dispondría de cuatro perfiles de usuario para crear; reduciendo así la complejidad de implementación y dando un trato equitativo a cualquier usuario que quiera acceder a la plataforma.
### Tipos de suscripción
¿Cuántas suscripciones se deberían añadir a la aplicación? ¿Debería haber siquiera suscripción?

La opción más favorable fue permitir una opción gratuita y proporcionar una suscripción de pago. 

También se barajó aplicar otros métodos empleados en el mercado, como añadir varios niveles de membresía o restringirlo según la cantidad de anuncios que se pudiesen añadir, o incluso que hubiera contenido en alquiler. Sin embargo, tras realizar una reunión, se acordó buscar el beneficio de los usuarios frente a maximizar los ingresos que pudiese generar el producto. Por tanto, se optó por tener una suscripción gratuita y una suscripción de pago.

En caso de querer aumentar el número de tipos de suscripciones, se decidió reflejar la suscripción en el modelo de datos, en vez de quedarlo como un atributo simple del usuario.
### Conflictos de los requisitos
Durante la fase inicial se solucionaron una serie de conflictos, según su prioridad, mediante un debate grupal. 

También se eliminaron varios requisitos debido a que eran redundantes con otros.