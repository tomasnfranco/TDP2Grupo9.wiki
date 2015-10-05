# Preguntar en una publicación

* Uri: */api/mensaje*
* Method: **POST**

## Parámetros

* texto=\<string\> (pregunta o comentario)
* publicacion=\<int\> (id de la publicacion)
* token=\<string\>

## Devuelve

* Estado: 201 CREATED
* Mensaje completo en JSON 

### Ejemplo:  
```JSON
{
  "id": 1,
  "fechaPregunta": "2015-10-05T21:25:31Z",
  "fechaRespuesta": "2015-10-05T21:25:31Z",
  "publicacion": {
    "id": 1
  },
  "respuesta": "",
  "texto": "Tuvo Rabia?",
  "usuarioPregunta": {
    "id": 1
  },
  "usuarioPreguntaNombre": "diegomeller"
}
```
### Estados Incorrectos

* Estado **403 Forbidden** Si el usuario que quiere preguntar es el mismo que realizo la publicación
* Estado **422 Unprocessable Entity** Si el id de la publicación no existe en la base de datos

# Responder una Pregunta en una publicación

* Uri: */api/mensaje/responder*
* Method: **POST**

## Parámetros

* texto=\<string\> (pregunta o comentario)
* mensaje=\<int\> (id del mensaje)
* token=\<string\>

## Devuelve

* Estado: 200 Ok

# Obtener Mensajes de una Publicacion

* Uri: */api/publicacion/mensajes*
* Method: **GET**

## Parámetros

* publicacion=\<int\> (id de la publicacion)
* token=\<string\>

## Devuelve

* Estado: 200 Ok
* Listado de Mensajes en JSON 

### Ejemplo:  
```JSON
[
  {
    "id": 1,
    "fechaPregunta": "2015-10-05T21:25:31Z",
    "pregunta": "Tuvo Rabia?",
    "fechaRespuesta": "2015-10-05T21:30:47Z",
    "respuesta": "Nooo, jamas, que yo sepa :P",
    "usuarioPregunta": "diegomeller"
  },
  {
    "id": 2,
    "fechaPregunta": "2015-10-05T21:39:27Z",
    "pregunta": "Tiene tendencias homosexuales?",
    "fechaRespuesta": "",
    "respuesta": null,
    "usuarioPregunta": "diegomeller"
  }
]
```