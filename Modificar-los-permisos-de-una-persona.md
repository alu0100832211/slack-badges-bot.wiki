Para modificar los permisos de una persona se debe hacer una petición POST a la URL de la api con terminación **/persons/permissions/set**
Por ejemplo: _http://vituin-chat.iaas.ull.es/api/persons/permissions/set_

En el cuerpo de la petición se debe incluir la siguiente estructura JSON:
```json
{
   "person_id": "id de la persona",
   "permissions": ["permiso", "permiso", "permiso"]
}
```