## Diagrama de relación de paquetes

![diagrama paquetes](imagenes/ERD.png)

## Diagrama de relación de Entidades  
![diagrama de entidades](imagenes/diagramadepaquetes.png)

_Usuario_: Es la Entidad que administra y gestiona la aplicación .Es el encargado de crear ,modificar y eliminar las Actividades propias, asi como de agregarlas a alguno de sus Calendarios.Posee la funcionalidad de enviar las invitaciones y aceptar las invitaciones de otras Actividades, siempre y cuando no se superpongan con las que ya posee.

_Calendario_: Cada calendario es un contenedor de Actividades asociadas a un Usuario que cumple el rol de dueño. También tiene asociadas las Actividades a las cuales se le ha enviado una Invitación al Usuario dueño y este las aceptara. 

_Actividades_: Las actividades son el conjunto de datos relacionados que componen la reunion de uno o mas Usuarios. Estas contienen un usuario dueño, quien es el encargado de manejar la misma. Una lista de invitados, usuarios invitados a participar a la reunión en cuestión. Una sala, la cual cumple un rol de ubicacion para el evento. Un conjunto de fechas de inicio y fin de la actividad.

_Sala_: Este elemento representa la ubicacion fisica en donde se realizaria una Actividad. Contiene un listado de actividades asociadas a esta , con el fin de evitar poseer mas de una Actividad en el mismo tiempo de ocupada.

_Invitación_: Una invitación es la relación entre el usuario invitado y una actividad a la cual fue solicitado . Cada usuario contiene un listado donde almacena las invitaciones y le da el poder de gestionarlas para Aceptarlas o Rechazarlas.