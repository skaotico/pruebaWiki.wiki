En este apartado se describen cada endpint que expone el proyecto 


## Controller User

Postman Collection : [controlador Usuario.postman_collection.json](https://github.com/skaotico/pruebaWiki/files/15325426/controlador.Usuario.postman_collection.json)
 
| Endpoint |Descripción| type  | url |Request|Response|
|----------|------|----------|----------|:---:|:---:|
| /prueba/usuario    |Metodo encargado de listar Usuarios| Get  | localhost:3000/prueba/usuario   |-|[json prueba 1.json](https://github.com/skaotico/pruebaWiki/files/15325344/json.prueba.1.json)|
|  /prueba/usuario   |Metodo encargado de persistir el usuario| Post  | localhost:3000/prueba/usuario  |```{'nombre':'prueba','edad':12} ```|----|
|/prueba/usuario    |Metodo encargado de realizar eliminacion logica del usuario| Delete  |  localhost:3000/prueba/usuario  |```{'nombre':'prueba','edad':12} ```|----|

