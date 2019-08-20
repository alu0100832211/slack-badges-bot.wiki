Se puede usar la [interfaz de línea de comandos](https://github.com/alu0100832211/badge-cli) para crear un badge.
Para crear un badge se envía una peticion POST http://vituin-chat.iaas.ull.es/api/badges/create.

**Cabecera**

La cabecera tiene que tener el campo `Content-Type: application/json`

**Cuerpo**

Datos codificados en JSON con una de las siguientes estructuras:

**Imagen alojada en local**

Codificar mediante [Datos URIs](https://developer.mozilla.org/es/docs/Web/HTTP/Basics_of_HTTP/Datos_URIs)
```json
{
"name": "nombre de la medalla",
"description": "descripción de la medalla",
"criteria": [
    "criterio 1",
    "criterio 2", 
    "criterio 3",
    "se tienen que especificar 1 o más criterios"
],
"image": "data:[<mediatype>][;base64],<data>" 
}
```
########La interfaz de línea de comandos codifica la imagen y añade el parámetro "image" con los datos URIs codificados, por lo que se puede omitir.

**Imagen alojada en una URL**
```json
{
"name": "nombre de la medalla",
"description": "descripción de la medalla",
"criteria": [
    "criterio 1",
    "criterio 2", 
    "criterio 3",
    "se tienen que especificar 1 o más criterios"
],
"image": "URL"
}
```

************

**Comprobación de errores**

* En caso de enviar ambos parametros, se usará image_data en primer lugar
* La petición tiene que tener los **cuatro parámetros** de la estructura indicada
* **name** debe ser un string y no puede ser similar al name de otra medalla ya creada
* **description** debe ser un string de al menos 6 caracteres.
* **criteria** debe contener una lista con al menos un criterio para ganar la medalla

**Comprobación de errores en la imagen**

* Debe tener formato png
* Debe tener un tamaño no superior a 1000x1000

 * TODO: comprobar imágenes para que no se pueda subir código malicioso al servidor, por ejemplo.

**Funcionamiento**
1. **WebService** comprueba errores de formato en la petición POST recibida.
1. **WebService** Si todo está bien se guarda la imagen recibida en ```badges/{temp_id}.png```.
1. **WebService** llama a BadgeService.create, pasandole: nombre, descripción, criterios y ruta de la imagen.
1. **BadgeService.create** crea un objeto Badge y llama a EntityRepository.save con ese objeto.
1. **EntityRepository.save** persiste la entidad, cambiando el nombre de la imagen a ```badges/{badge_id}.png```.
