# Crear Alerta

* Uri: */api/alerta*
* Method: **POST**

## Parámetros

* especie=\<int\> (id)
* token=\<string\>

### Parámetros optativos

* color=\<int\> (id)
* edad=\<int\> (id)
* sexo=\<int\> (id)
* tamanio=\<int\> (id)
* castrado=\<int\> (id)
* compatibleCon=\<int\> (id) 
* energia=\<int\> (id) 
* papelesAlDia=\<int\> (id) 
* proteccion=\<int\> (id) 
* vacunasAlDia=\<int\> (id) 
* nombre=\<string\> (default Alerta\<id\>)
* latitud=\<double\> (default latitud del usuario que genera la publicación)
* longitud=\<double\> (default longitud del usuario que genera la publicación)
* distancia=\<double\> (default 0)
* tipoPublicacion=\<int\> (default 1)
* requiereCuidadosEspeciales=\<boolean\> (default false)
* necesitaTransito=\<boolean\> (default false)

## Devuelve

* Estado: 201 CREATED
* Alerta completa en JSON 

### Ejemplo:  
```JSON
{
  "class": "server.Alerta",
  "id": 2,
  "castrado": null,
  "color": null,
  "compatibleCon": null,
  "distancia": 0.0,
  "edad": null,
  "energia": null,
  "especie": {
    "class": "server.Especie",
    "id": 1
  },
  "fechaCreacion": "2015-10-22T02:05:06Z",
  "latitud": -58.4621224,
  "longitud": -34.6035515,
  "necesitaTransito": false,
  "nombre": "Alerta2",
  "papelesAlDia": null,
  "proteccion": null,
  "raza": null,
  "requiereCuidadosEspeciales": false,
  "sexo": null,
  "tamanio": null,
  "tipoPublicacion": 1,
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
    "id": 12
  },
  "compatibleCon": null,
  "distancia": 0.0,
  "edad": null,
  "energia": null,
  "especie": {
    "class": "server.Especie",
    "id": 1
  },
  "fechaCreacion": "2015-10-22T02:05:01Z",
  "latitud": -58.4621224,
  "longitud": -34.6035515,
  "necesitaTransito": false,
  "nombre": "Alerta1",
  "papelesAlDia": null,
  "proteccion": null,
  "raza": null,
  "requiereCuidadosEspeciales": false,
  "sexo": null,
  "tamanio": null,
  "tipoPublicacion": 1,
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
* Listado de Alertas completo en JSON **(VER SI SE NECESITAN MENOS DATOS)**

### Ejemplo:  
```JSON
[
  {
    "class": "server.Alerta",
    "id": 1,
    "castrado": null,
    "color": {
      "class": "server.Color",
      "id": 12
    },
    "compatibleCon": null,
    "distancia": 0.0,
    "edad": null,
    "energia": null,
    "especie": {
      "class": "server.Especie",
      "id": 1
    },
    "fechaCreacion": "2015-10-22T02:05:01Z",
    "latitud": -58.4621224,
    "longitud": -34.6035515,
    "necesitaTransito": false,
    "nombre": "Alerta1",
    "papelesAlDia": null,
    "proteccion": null,
    "raza": null,
    "requiereCuidadosEspeciales": false,
    "sexo": null,
    "tamanio": null,
    "tipoPublicacion": 1,
    "usuario": {
      "class": "server.Usuario",
      "id": 1
    },
    "vacunasAlDia": null
  },
  {
    "class": "server.Alerta",
    "id": 2,
    "castrado": null,
    "color": null,
    "compatibleCon": null,
    "distancia": 0.0,
    "edad": null,
    "energia": null,
    "especie": {
      "class": "server.Especie",
      "id": 1
    },
    "fechaCreacion": "2015-10-22T02:05:06Z",
    "latitud": -58.4621224,
    "longitud": -34.6035515,
    "necesitaTransito": false,
    "nombre": "Alerta2",
    "papelesAlDia": null,
    "proteccion": null,
    "raza": null,
    "requiereCuidadosEspeciales": false,
    "sexo": null,
    "tamanio": null,
    "tipoPublicacion": 1,
    "usuario": {
      "class": "server.Usuario",
      "id": 1
    },
    "vacunasAlDia": null
  }
]
```

# Actualizar una Alerta

* Uri: */api/alerta/update*
* Method: **POST**

## Parámetros

* alerta=\<int\> (id)
* token=\<string\>

### Parámetros optativos

* especie=\<int\> (id)
* color=\<int\> (id o null)
* edad=\<int\> (id o null)
* sexo=\<int\> (id o null)
* tamanio=\<int\> (id o null)
* castrado=\<int\> (id o null)
* compatibleCon=\<int\> (id o null) 
* energia=\<int\> (id o null) 
* papelesAlDia=\<int\> (id o null) 
* proteccion=\<int\> (id o null) 
* vacunasAlDia=\<int\> (id o null) 
* nombre=\<string\> (default Alerta\<id\>)
* latitud=\<double\> (default latitud del usuario que genera la publicación)
* longitud=\<double\> (default longitud del usuario que genera la publicación)
* distancia=\<double\> (default 0)
* tipoPublicacion=\<int\> (default 1)
* requiereCuidadosEspeciales=\<boolean\> (default false)
* necesitaTransito=\<boolean\> (default false)

** Si la alerta tenia algún parámetro optativo como __COLOR__ y este se quito se deberá mandar null, en caso de que nunca haya estado seleccionado se puede no mandar**

## Devuelve

* Estado: 200 OK
* Alerta completa en JSON 

### Ejemplo:  
```JSON
{
  "class": "server.Alerta",
  "id": 2,
  "castrado": null,
  "color": null,
  "compatibleCon": null,
  "distancia": 0.0,
  "edad": null,
  "energia": null,
  "especie": {
    "class": "server.Especie",
    "id": 2
  },
  "fechaCreacion": "2015-10-22T02:05:06Z",
  "latitud": -58.4621224,
  "longitud": -34.6035515,
  "necesitaTransito": false,
  "nombre": "Alerta2",
  "papelesAlDia": null,
  "proteccion": null,
  "raza": null,
  "requiereCuidadosEspeciales": false,
  "sexo": null,
  "tamanio": null,
  "tipoPublicacion": 1,
  "usuario": {
    "class": "server.Usuario",
    "id": 1
  },
  "vacunasAlDia": null
}
```