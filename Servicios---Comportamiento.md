## Comportamiento Servicios ante situaciones Especificas

### Usuario - Quiero la información de un usuario especifico.
* getUsuario(idUsuario) = @Path("/{id}")

Al momento de realizar una solicitud GET siguiendo el path usuario/id el sistema realiza estos pasos para retornar el Usuario poseedor de dicho ID y con este luego poder enviar el conjunto de datos asociados. 

![diagrama](https://github.com/elmuddy/ArquiWebV2/blob/master/imagenes/usuario/getUsuario(id).png)

### Actividad - Quiero que en base a un  nueva actividad se genere un listado de actividades que se superpongan con ella.
* getActividadesSuperpuestasUsuario(idUsuario,idActividad) = @Path("/{get_actividades_usuario_superpuestas}")

Al momento de realizar una solicitud GET siguiendo el path actividades/get_actividades_usuario_superpuestas el sistema realiza estos pasos para retornar el listado de actividades que se superpongan con la nueva actividad en base a su fecha Inicial y Final.

![diagrama](https://github.com/elmuddy/ArquiWebV2/blob/master/imagenes/usuario/actividades_super.png)
