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

* En caso de enviar ambos parametros, se usará image_data en primer lugar
* En caso de faltar uno o más de los tres parámetros requeridos se devolverá un error
* En caso de solicitar crear una medalla con un nombre similar al de otra que esté creada, se devolverá un error
* En caso de enviar una url o una imagen mal codificada se devolverá un error

 * TODO: comprobar imágenes para que no se pueda subir código malicioso al servidor, por ejemplo.


