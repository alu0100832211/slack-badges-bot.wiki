![hexagonal](https://herbertograca.files.wordpress.com/2017/03/hexagonal-arch-4-ports-adapters2.png?w=1100)
![hexagonal2](https://miro.medium.com/max/1400/1*yR4C1B-YfMh5zqpbHzTyag.png)

* **Puerto primario**: la aplicación recibe órdenes (por ejemplo para la API y el Bot el puerto sería BadgeService). 
* **Puerto secundario**: la aplicación lo usa (por ejemplo la clase EntityRepository que usa BadgeService para la persistencia). Siempre se define como una clase abstracta/interfaz para indicar a la infraestructura cómo implementarlo.

* Adaptador: son elementos de la capa de infraestructura que implementan un puerto primario, por ejemplo WebService y SlackClient s
