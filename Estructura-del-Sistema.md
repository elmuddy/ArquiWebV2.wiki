## Diagrama de relación de paquetes

![diagrama de entidades](https://github.com/elmuddy/ArquiWebV2/blob/master/imagenes/diagrama de paquetes.png)

En este diagrama se muestra la relacion que existe entre los paquetes.

## Diagrama de relación de Entidades  
![diagrama paquetes](https://github.com/elmuddy/ArquiWebV2/blob/master/imagenes/ERD.png)

* _Usuario_: Es la Entidad que administra y gestiona la aplicación .Es el encargado de crear ,modificar y eliminar las Actividades propias, asi como de agregarlas a alguno de sus Calendarios.Posee la funcionalidad de enviar las invitaciones y aceptar las invitaciones de otras Actividades, siempre y cuando no se superpongan con las que ya posee.

* _Calendario_: Cada calendario es un contenedor de Actividades asociadas a un Usuario que cumple el rol de dueño. También tiene asociadas las Actividades a las cuales se le ha enviado una Invitación al Usuario dueño y este las aceptara. 

* _Actividades_: Las actividades son el conjunto de datos relacionados que componen la reunion de uno o mas Usuarios. Estas contienen un usuario dueño, quien es el encargado de manejar la misma. Una lista de invitados, usuarios invitados a participar a la reunión en cuestión. Una sala, la cual cumple un rol de ubicacion para el evento. Un conjunto de fechas de inicio y fin de la actividad.

* _Sala_: Este elemento representa la ubicacion fisica en donde se realizaria una Actividad. Contiene un listado de actividades asociadas a esta , con el fin de evitar poseer mas de una Actividad en el mismo tiempo de ocupada.

* _Invitación_: Una invitación es la relación entre el usuario invitado y una actividad a la cual fue solicitado . Cada usuario contiene un listado donde almacena las invitaciones y le da el poder de gestionarlas para Aceptarlas o Rechazarlas.

## Diagrama de relación de Servicios
![diagrama de servicios](https://github.com/elmuddy/ArquiWebV2/blob/master/imagenes/Dservicios.png)

Los servicios DAO poseen las funcionalidades asociadas a las Entidades con el respectivo nombre. En estas funcionalidades estan las consultas JPQL a la Base de Datos y el conjunto de normas que deben cumplirse para el funcionamiento de la aplicacion.

## Servicios REST
Por cada dupla de entidad-servicio se le asocia un servicio REST correspondiente para que el usuario pueda consumirlo, estos incluyen:

* Usuario_REST : Se ocupa de todo lo relacionado con las consultas a Usuarios, creación, modificación y borrado del mismo. Todo esto ocurre bajo el @Path("/usuarios").

* Calendario_REST: Se ocupa de todo lo relacionado con las consultas a Calendario, creación, modificación y borrado del mismo. Todo esto ocurre bajo el @Path("/calendarios").

* Sala_REST: Se ocupa de todo lo relacionado con las consultas a Sala, creación, modificación y borrado del mismo.Todo esto ocurre bajo el @Path("/salas").

* Actividad_REST: Se ocupa de todo lo relacionado con las consultas a Actividad, creación, modificación y borrado del mismo.Todo esto ocurre bajo el @Path("/actividades").

