# Servicios requeridos para la aplicación 
## A : Inicializar la base, si no está inicializada.
> Para realizar este pedido se  incorporo una propiedad en el archivo persistence.xml bajo la propiedad 			> .../MakeMyMeetingDB?createDatabaseIfNotExist=true" />

## B : Crear usuarios, calendarios

> Para las creaciones de los Usuarios se desarrollo un método crearUsuario() que se encuentra en servicios/DAOUsuario.
> A demás de crear una instancia de la clase Usuario la persiste a la Base de Datos .  
> Para las creaciones de los Calendarios se desarrollo un método crearCalendario() que se encuentra en 
> servicios/DAOCalendario. Este posee una variable *duenio* que cumpliría la asociación con la entidad Usuario.

## C

### Consulta de todos los datos de un usuario
> Para traer los datos de un Usuario se realizo una consulta a la jpql a la Base de Datos pidiendo que retorne el usuario en base a un ID.

### Dado un usuario y un día, retornar todas sus reuniones
> Para traer todas las Actividades de un Usuario en un Día  se realizo una consulta a la jpql a la Base de Datos pidiendo que retorne un listado de Actividades que coincidan en su duenio(Usuario) y la fecha de inicio o fin de la actividad con respecto a la actividad pasada por parámetro. 

### Dado un usuario y un rango de fechas, retornar todas sus reuniones.
>  Para traer todas las Actividades de un Usuario entre dias , se realizo una consulta a la jpql a la Base de Datos pidiendo que retorne un listado de Actividades que coincidan en su duenio(Usuario) y que posean su fecha de inicio y de fin entre las fechas dadas.Todas las que cumplan con las condiciones serán retornadas en un listado de actividades.

### Dado un usuario y una nueva reunión, retornar todas las reuniones que se superpongan con la nueva reunión.
> Para traer todas las Actividades de un Usuario que se superpongan con una nueva Actividad se realizo una consulta que compare la nueva actividad con las otras del usuario a través del sus fechas inicio y fin. Todas las que cumplan con las condiciones serán retornadas en un listado de actividades

## D : Crear reuniones
> Para las creaciones de las Actividades se desarrollo un método crearActividad() que se encuentra en servicios/DAOActividad.
> A demás de crear una instancia de la clase Actividad la persiste a la Base de Datos .
>Para crear una Actividad antes se debe tener un Calendario y un Usuario  para asociarlos .
>Luego de la creación de la Actividad, esta se va a ver con una Sala vacía hasta que  se le asigne una Sala disponible.


## E : Consultar reuniones y sus propiedades
> Para traer los datos de todas las Actividades se diseño el método getActividades() que utiliza consultas JPQL para la 
> cual retornar un listado de todas las Actividades existentes en la Base de Datos .

## F : Seleccionar reuniones de un usuario en una franja de tiempo utilizando consultas JPQL  
> Para traer los datos de todas las Actividades de un Usuario que estén entre un rango de fechas se diseño el método  
> tiempoLibreUsuario() el cual nos otorga un listado de actividades que estén entre un rango de fechas y estén asociadas a 
> dicho Usuario.