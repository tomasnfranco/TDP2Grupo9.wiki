# Crear Alerta

* Uri: */api/alerta*
* Method: **POST**

## Parámetros

* color=\<int\> (id)
* especie=\<int\> (id)
* edad=\<int\> (id)
* sexo=\<int\> (id)
* tamanio=\<int\> (id)
* token=\<string\>

### Parámetros optativos

* castrado=\<int\> (id) (obtiene el default id:3, tipo:'Desconocido')
* compatibleCon=\<int\> (id) (obtiene el default id:3, compatibleCon:'No Aplica')
* energia=\<int\> (id) (obtiene el default id:4, tipo:'No Aplica')
* papelesAlDia=\<int\> (id) (obtiene el default id:3, tipo:'No Aplica')
* proteccion=\<int\> (id) (obtiene el default id:4, tipo:'No Aplica')
* vacunasAlDia=\<int\> (id) (obtiene el default id:3, tipo:'Desconocido')
* nombre=\<string\> (default Alerta\<id\>)
* latitud=\<double\> (default latitud del usuario que genera la publicación)
* longitud=\<double\> (default longitud del usuario que genera la publicación)
* distancia=\<double\> (default 0)

## Devuelve

* Estado: 201 CREATED
* Alerta completa en JSON 

### Ejemplo:  
```JSON
{
  "class": "server.Alerta",
  "id": 1,
  "castrado": null,
  "color": {
    "class": "server.Color",
    "id": 1
  },
  "compatibleCon": null,
  "distancia": 0.0,
  "edad": {
    "class": "server.Edad",
    "id": 1
  },
  "energia": null,
  "especie": {
    "class": "server.Especie",
    "id": 1
  },
  "fechaCreacion": "2015-10-11T15:27:56Z",
  "latitud": 0.0,
  "longitud": 0.0,
  "nombre": "Alerta1",
  "papelesAlDia": null,
  "proteccion": null,
  "raza": {
    "class": "server.Raza",
    "id": 1
  },
  "sexo": {
    "class": "server.Sexo",
    "id": 1
  },
  "tamanio": {
    "class": "server.Tamanio",
    "id": 1
  },
  "usuario": {
    "class": "server.Usuario",
    "id": 1
  },
  "vacunasAlDia": null
}
```
# Ver Alerta

* Uri: */api/alerta/\<id\>*
* Method: **GET**

## Parámetros

* token=\<string\>

## Devuelve

* Estado: 200 OK
* Alerta completa en JSON 

### Ejemplo:  
```JSON
{
  "class": "server.Alerta",
  "id": 1,
  "castrado": null,
  "color": {
    "class": "server.Color",
    "id": 1
  },
  "compatibleCon": null,
  "distancia": 0.0,
  "edad": {
    "class": "server.Edad",
    "id": 1
  },
  "energia": null,
  "especie": {
    "class": "server.Especie",
    "id": 1
  },
  "fechaCreacion": "2015-10-11T15:27:56Z",
  "latitud": 0.0,
  "longitud": 0.0,
  "nombre": "Alerta1",
  "papelesAlDia": null,
  "proteccion": null,
  "raza": {
    "class": "server.Raza",
    "id": 1
  },
  "sexo": {
    "class": "server.Sexo",
    "id": 1
  },
  "tamanio": {
    "class": "server.Tamanio",
    "id": 1
  },
  "usuario": {
    "class": "server.Usuario",
    "id": 1
  },
  "vacunasAlDia": null
}
```

# Eliminar Alerta

* Uri: */api/alerta/\<id\>*
* Method: **DELETE**

## Parametros

* token=\<string\>

## Devuelve

* Estado 204 NO CONTENT

# Eliminar Alerta (Segunda manera)

* Uri: */api/alerta/delete*
* Method: **POST**

## Parametros

* token=\<string\>
* alerta=\<long\> (id de la alerta)

## Devuelve

* Estado 204 NO CONTENT

# Mis Alertas

* Uri: */api/alerta/misAlertas*
* Method: **GET**

## Parámetros

* token=\<string\>

## Devuelve

* Estado: 200 OK
* Listado de Alertas completo en JSON (VER SI SE NECESITAN MENOS DATOS)

### Ejemplo:  
```JSON
[
  {
    "class": "server.Alerta",
    "id": 2,
    "castrado": null,
    "color": {
      "class": "server.Color",
      "id": 1
    },
    "compatibleCon": null,
    "distancia": 0.0,
    "edad": {
      "class": "server.Edad",
      "id": 1
    },
    "energia": null,
    "especie": {
      "class": "server.Especie",
      "id": 1
    },
    "fechaCreacion": "2015-10-11T15:41:31Z",
    "latitud": 0.0,
    "longitud": 0.0,
    "nombre": "Alerta2",
    "papelesAlDia": null,
    "proteccion": null,
    "raza": {
      "class": "server.Raza",
      "id": 1
    },
    "sexo": {
      "class": "server.Sexo",
      "id": 1
    },
    "tamanio": {
      "class": "server.Tamanio",
      "id": 1
    },
    "usuario": {
      "class": "server.Usuario",
      "id": 1
    },
    "vacunasAlDia": null
  },
  {
    "class": "server.Alerta",
    "id": 3,
    "castrado": null,
    "color": {
      "class": "server.Color",
      "id": 1
    },
    "compatibleCon": null,
    "distancia": 0.0,
    "edad": {
      "class": "server.Edad",
      "id": 1
    },
    "energia": null,
    "especie": {
      "class": "server.Especie",
      "id": 1
    },
    "fechaCreacion": "2015-10-11T15:41:32Z",
    "latitud": 0.0,
    "longitud": 0.0,
    "nombre": "Alerta3",
    "papelesAlDia": null,
    "proteccion": null,
    "raza": {
      "class": "server.Raza",
      "id": 1
    },
    "sexo": {
      "class": "server.Sexo",
      "id": 1
    },
    "tamanio": {
      "class": "server.Tamanio",
      "id": 1
    },
    "usuario": {
      "class": "server.Usuario",
      "id": 1
    },
    "vacunasAlDia": null
  },
  {
    "class": "server.Alerta",
    "id": 4,
    "castrado": null,
    "color": {
      "class": "server.Color",
      "id": 1
    },
    "compatibleCon": null,
    "distancia": 0.0,
    "edad": {
      "class": "server.Edad",
      "id": 1
    },
    "energia": null,
    "especie": {
      "class": "server.Especie",
      "id": 1
    },
    "fechaCreacion": "2015-10-11T15:41:32Z",
    "latitud": 0.0,
    "longitud": 0.0,
    "nombre": "Alerta4",
    "papelesAlDia": null,
    "proteccion": null,
    "raza": {
      "class": "server.Raza",
      "id": 1
    },
    "sexo": {
      "class": "server.Sexo",
      "id": 1
    },
    "tamanio": {
      "class": "server.Tamanio",
      "id": 1
    },
    "usuario": {
      "class": "server.Usuario",
      "id": 1
    },
    "vacunasAlDia": null
  }
]
```