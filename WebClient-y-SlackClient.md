# WebClient
Esta clase representa la API, es una aplicación que aloja los ficheros JSON que son comprobados por el estándar de OpenBadges para hacer las validaciones. 

### Funcionalidades
1. Generar ficheros JSON con el estándar de OpenBadges para las medallas y awards que hay en la aplicación (BadgeService)
2. Manejar las peticiones para crear nuevas medallas
----------------------------------------------------------------------------------------
# SlackClient
Esta clase maneja los mensajes que llegan cuando se usa el comando /badge en slack

### Funcionalidades
1. Listar todas las medallas existentes
2. Asignar una medalla a un usuario de slack
3. Listar las asignaciones de medallas a un usuario
-------------------------------------------------------------------------------------
### Funcionamiento
La aplicación instancia estas dos clases y las hace funcionar siempre a la vez para tener toda la funcionalidad.
Por lo tanto tiene sentido que por cada espacio de trabajo hay una instancia de la aplicación en un peurto distinto, pero para aprovechar el asincronismo también tiene sentido darle la funcinoalidad de atender múltiples espacios de slack creando una aplicación por cada espacio en el mismo proceso. 

