![hexagonal](https://herbertograca.files.wordpress.com/2017/03/hexagonal-arch-4-ports-adapters2.png?w=1100)
![hexagonal2](https://miro.medium.com/max/1400/1*yR4C1B-YfMh5zqpbHzTyag.png)
### Concepto de puertos y adaptadores
La aplicación tienen puertos y la infraestructura implementa adaptadores que usan los puertos

* **Puerto primario**: la aplicación recibe órdenes. Por ejemplo para la API y el Bot el puerto sería BadgeService porque expone una interfaz para hacer las operaciones de crear, listar medallas y crear, listar concesiones (awards). 
* **Puerto secundario**: la aplicación lo usa (por ejemplo la clase EntityRepository que usa BadgeService para la persistencia). Siempre se define como una clase abstracta/interfaz para indicar a la infraestructura cómo implementarlo.

* Adaptador: son elementos de la capa de infraestructura que implementan un puerto primario, por ejemplo WebService y SlackClient.
