La aplicación lleva un sistema de **Token** con lo cual se le permite un acceso a las funcionalidades especificas.

Para usar estos,  sistema verifica el nombre de usuario y contraseña de la entidad Usuario a través de sus atributos **username** y **password**. 



Si la autenticacion de Usuario es correcta se genera un token de acceso y se guarda en una estructura de Hashtable.

Cada vez que el Usuario quiera consumir un servicio REST el sistema se ocupara de verificar si su autenticacion es correcta revisando en la estructura del Hashtable con la idea de generar mas seguridad entre transacciones .