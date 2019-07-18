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

Ambas clases son sub-aplicaciones de una aplicación global porque su funcionamiento siempre es en conjunto. Para aprovechar el asincronismo se podría plantear cómo atender varios espacios de trabajo de slack con la misma aplicación.

