Para crear un badge se debe enviar una peticion POST http://vituin-chat.iaas.ull.es/api/badges/create
 con un json en uno de los siguientes formatos:

**Imagen binaria**
```json
{
"name": "nombre de la medalla",
"description": "descripción de la medalla",
"criteria": [
    "criterio 1",
    "criterio 2", 
    "criterio 3",
    "se pueden especificar 0 o más criterios"
],
"image_data": "datos binarios de la imagen codificado en base64"
}
```
**Imagen alojada**
```json
{
"name": "nombre de la medalla",
"description": "descripción de la medalla",
"criteria": [ 
    "criterio 1",
    "criterio 2", 
    "criterio 3",
    "se pueden especificar 0 o más criterios"
],
"image_url": "url de la imagen"
}
```

Comprobación de errores
-----------------------
* En caso de enviar ambos parametros, se usará image_data en primer lugar
* La petición tiene que tener los **cuatro parámetros** de una de las dos opciones (imagen binaria o alojada)
* **name** debe ser un string y no puede ser similar al name de otra medalla ya creada
* **description** debe ser un string de al menos 6 caracteres.
* **criteria** debe contener una lista con al menos un criterio para ganar la medalla
### Comprobaciónd de errores en la imagen
* Debe tener formato png
* Debe tener un tamaño no superior a 1000x1000

 * TODO: comprobar imágenes para que no se pueda subir código malicioso al servidor, por ejemplo.


