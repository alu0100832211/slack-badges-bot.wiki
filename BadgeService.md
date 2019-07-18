Esta clase proporciona una interfaz para la gestión interna de las medallas.

## Funcionalidades
### Operaciones sobre Asociaciones (Awards), Personas (Persons) y Medallas (Badges):
* **Crear** nueva **asociación** o **medalla**: La persona se crea automáticamente cuando se crea una asociación.
* **Listar** todas las **personas**, **asociaciones**, **medallas**.
* **Borrar** una **asociación** o **medalla**: Si se borra una medalla, se borran todas sus asociaciones. Si se borran la última asociación de una persona, se borra también la persona. También borrar el fichero de persistencia.
* **Listar** **asociaciones** persona-medalla **de una persona**

### Comprobación de errores
* Existe medalla: devuelve verdadero si hay una medalla con un **nombre** *similar*
* Existe persona: hay una persona con un **email** *igual* (un email sólo puede estar asociado a un slack_id)
* Existe asociación persona-medalla (award): hay una asociación de la **persona** con la **medalla** 
### Coherencia
1. La **personas** de cada **asociación** persona-medalla existe. Si no, se borra la asociación.
1. La **medallas** de cada **asociación** persona-medalla existe. Si no, se borra la asociación.
1. Cada **persona** tiene al menos una **asociación**. Si no, se borra la persona.
1. Cada fichero responde a uno de los objetos.

*********************

Proceso de funcionamiento
=========================
* **Inicialización**:
1. Persistencia: recuperar objetos Issuer, Person, Badges, Awards

