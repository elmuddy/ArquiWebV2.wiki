## Comportamiento -  getActividadesSuperpuestasUsuario()

### Usuario
* getUsuario(idUsuario) = @Path("/{id}")

Al momento de realizar una solicitud GET siguiendo el path usuario/id el sistema realiza estos pasos para retornar el Usuario poseedor de dicho ID:

1 ![diagrama](imagenes\usuario getUsuario(id).png)

### Actividad
* getActividadesSuperpuestasUsuario = @Path("/get_actividades_usuario_superpuestas")

Al momento de realizar una solicitud GET  el sistema realiza estos pasos para retornar un listado de Actividades de Usuario que se superponen con dicha actividad:
2 ![diagrama](imagenes\actividad getActividadesSuperpuestasUsuario.png)

Para este diagrama se simplifico la forma visual de los getUsuario(id) y getActividad(id) ya que con el diagrama 1 anterior se muestra sus pasos. 

