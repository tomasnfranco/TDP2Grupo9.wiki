# Tipo de Publicaciones

1) Publicación de Mascota en Adopción

# Publicar Mascota en Adopción

* Uri: */api/publicacion*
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
* tipoPublicacion=\<int\> (default 1)
* nombreMascota=\<string\>
* condiciones=\<string\>
* requiereCuidadosEspeciales=\<boolean\> (default false)
* necesitaTransito=\<boolean\> (default false)
* videoLink=\<string\>
* latitud=\<double\> (default latitud del usuario que genera la publicación)
* longitud=\<double\> (default longitud del usuario que genera la publicación)
* direccion=\<string\>

## Devuelve

* Estado: 201 CREATED
* Publicación completa en JSON 

### Ejemplo:  
```JSON
{
  "id": 1,
  "activa": true,
  "castrado": {
    "id": 1
  },
  "color": {
    "id": 1
  },
  "compatibleCon": {
    "id": 1
  },
  "concretado": null,
  "condiciones": " ",
  "edad": {
    "id": 1
  },
  "energia": {
    "id": 1
  },
  "especie": {
    "id": 2
  },
  "fechaPublicacion": "2015-10-12T15:44:51Z",
  "fotos": [],
  "latitud": -58.367289,
  "longitud": -34.6454526,
  "necesitaTransito": false,
  "nombreMascota": "bobby",
  "papelesAlDia": {
    "id": 1
  },
  "preguntas": [],
  "proteccion": {
    "id": 2
  },
  "publicador": "{id:2,nombre:'email'}",
  "quierenAdoptar": [
    {
      "id": 1
    }
  ],
  "raza": {
    "id": 1
  },
  "requiereCuidadosEspeciales": false,
  "sexo": {
    "id": 1
  },
  "tamanio": {
    "id": 1
  },
  "tipoPublicacion": 1,
  "vacunasAlDia": {
    "id": 1
  },
  "videoLink": " ",
  "distancia": 0.0,
  "publicadorNombre": "email",
  "publicadorId": 2,
  "direccion":""
}
```

# Búsqueda de Mascotas en Adopción

* Uri: */api/publicacion/buscar*
* Method: **GET**

## Parámetros

* token=\<string\>

### Parámetros optativos

#### Filtros

* tipoPublicacion=\<int\> (default 1)
* color=\<int\> (id)
* castrado=\<int\> (id)
* especie=\<int\> (id)
* compatibleCon=\<int\> (id)
* edad=\<int\> (id)
* energia=\<int\> (id)
* papelesAlDia=\<int\> (id)
* proteccion=\<int\> (id)
* raza=\<int\> (id)
* sexo=\<int\> (id)
* tamanio=\<int\> (id)
* vacunasAlDIa=\<int\> (id)
* distancia=\<double\> (mínima distancia a traer, default 10)

#### Configuración de la busqueda

* latitud=\<double\> (default 0)
* longitud=\<double\> (default 0)
* max=\<int\> (si no se manda trae todos)
* offset=\<int\> (trae a partir del registro que se pasa, default 0)
* orden=\<string\> (vacio o "distancia" ordena por distancia ascendente, "fechaAsc" ordena por fecha ascendente, "fechaDesc" ordena por fecha descendente)


## Devuelve

* Estado: 200 OK
* Publicaciones reducida en JSON (id, publicador (nombre de usuario), distancia (en km), foto (en base64 si tiene trae la primera de la publicación sino vacío), necesita transito, nombre de la mascota, si requiere cuidados especiales, las condiciones de adopción y la fecha de publicación)

### Ejemplo:  
```JSON
[
  {
    "id": 2,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 4.407217142675198,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "otto",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-11T15:44:51Z"
  },
  {
    "id": 3,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 6.966447993744197,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "panchita tiene pelos largos blancos y sucios por estar en el patio",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-10T15:44:51Z"
  },
  {
    "id": 1,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 10.82365210130203,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "bobby",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-12T15:44:51Z"
  }
]
```

# Mis Publicaciones

* Uri: */api/publicacion/misPublicaciones*
* Method: **GET**

## Parámetros

* token=\<string\>

### Parámetros optativos

#### Configuración de la búsqueda

* max=\<int\> (si no se manda trae todos)
* offset=\<int\> (trae a partir del registro que se pasa, default 0)

## Devuelve

* Estado: 200 OK
* Publicaciones reducida en JSON (id,publicador (nombre y id),distancia, foto (en base64 si tiene trae la primera de la publicación sino vacío),necesitaTransito, nombre de la mascota, requiereCuidadosEspeciales, condiciones y fecha de la publicación)

### Ejemplo:  
```JSON
[
  {
    "id": 1,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 10.82365210130203,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "bobby",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-12T15:44:51Z"
  },
  {
    "id": 2,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 4.407217142675198,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "otto",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-11T15:44:51Z"
  },
  {
    "id": 3,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 6.966447993744197,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "panchita tiene pelos largos blancos y sucios por estar en el patio",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-10T15:44:51Z"
  }
]
```

# Mis Postulaciones

* Uri: */api/publicacion/misPostulaciones*
* Method: **GET**

## Parámetros

* token=\<string\>

## Devuelve

* Estado: 200 OK
* Publicaciones reducida en JSON (id,publicador (nombre y id),distancia, foto (en base64 si tiene trae la primera de la publicación sino vacío),necesitaTransito, nombre de la mascota, requiereCuidadosEspeciales, condiciones y fecha de la publicación)

### Ejemplo:  
```JSON
[
  {
    "id": 1,
    "publicador": {
      "nombre": "email",
      "id": 2
    },
    "distancia": 10.82365210130203,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "bobby",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-12T15:44:51Z"
  }
]
```

# Quiero Adoptar

* Uri: */api/publicacion/quieroAdoptar*
* Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<int\> (id de la publicación)

## Devuelve

* Estado: 200 OK Si salio todo bien

### Estados Incorrectos

* Estado **403 Forbidden** Si el token no se corresponde con el usuario que publico esta adopción
* Estado **404 Not Found** Si el id de la publicación no existe en la base de datos
* Estado **405 Method Not Allowed** Si el usuario ya quiso adoptar esta mascota

# Cancelar Postulación

* Uri: */api/publicacion/cancelarPostulacion*
* Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<int\> (id de la publicación)

## Devuelve

* Estado: 200 OK Si salio todo bien

### Estados Incorrectos

* Estado **403 Forbidden** Si el token se corresponde con el usuario que publico esta adopción
* Estado **404 Not Found** Si el id de la publicación no existe en la base de datos
* Estado **405 Method Not Allowed** Si el usuario no quiso adoptar esta mascota

# Concretar Adopcion

* Uri: */api/publicacion/concretarAdopcion*
* Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<int\> (id de la publicación)
* quiereAdoptar=\<int\> (id del usuario al que se le va a dar la adopción)

## Devuelve

* Estado: 200 OK Si salio todo bien

### Estados Incorrectos

* Estado **400 Bad Request** Si no se envió el usuario que quiere adoptar (el id)
* Estado **401 Unauthorized** Si el token no corresponde al usuario que realizo la publicación
* Estado **403 Forbidden** Si el quiereAdoptar nunca pidió adoptar esta publicación
* Estado **404 Not Found** Si el id de la publicación no existe en la base de datos

# Editar Publicación

* Uri: */api/publicacion/update*
* Method: **POST**

## Parámetros

* publicacion=\<int\>
* token=\<string\>

### Parámetros optativos

* color=\<int\> (id)
* especie=\<int\> (id)
* edad=\<int\> (id)
* sexo=\<int\> (id)
* tamanio=\<int\> (id)
* castrado=\<int\> (id) (obtiene el default id:3, tipo:'Desconocido')
* compatibleCon=\<int\> (id) (obtiene el default id:3, compatibleCon:'No Aplica')
* energia=\<int\> (id) (obtiene el default id:4, tipo:'No Aplica')
* papelesAlDia=\<int\> (id) (obtiene el default id:3, tipo:'No Aplica')
* proteccion=\<int\> (id) (obtiene el default id:4, tipo:'No Aplica')
* vacunasAlDia=\<int\> (id) (obtiene el default id:3, tipo:'Desconocido')
* tipoPublicacion=\<int\> (default 1)
* nombreMascota=\<string\>
* condiciones=\<string\>
* requiereCuidadosEspeciales=\<boolean\> (default false)
* necesitaTransito=\<boolean\> (default false)
* videoLink=\<string\>
* latitud=\<double\> (default latitud del usuario que genera la publicación)
* longitud=\<double\> (default longitud del usuario que genera la publicación)
* direccion=\<string\>

**Los que no envia no los cambia, los que envia pisa, si estaba y se pasa null lo cambia a null, si estaba y no se envia deja lo que estaba, si estaba en null y se envia pone lo nuevo**

## Devuelve

* Estado: 200 OK
* Publicación completa en JSON 

### Ejemplo:  
```JSON
{
  "id": 1,
  "activa": true,
  "castrado": {
    "id": 1
  },
  "color": {
    "id": 1
  },
  "compatibleCon": {
    "id": 1
  },
  "concretado": null,
  "condiciones": " ",
  "edad": {
    "id": 1
  },
  "energia": {
    "id": 1
  },
  "especie": {
    "id": 2
  },
  "fechaPublicacion": "2015-10-12T15:44:51Z",
  "fotos": [],
  "latitud": -58.367289,
  "longitud": -34.6454526,
  "necesitaTransito": false,
  "nombreMascota": "bobby",
  "papelesAlDia": {
    "id": 1
  },
  "preguntas": [],
  "proteccion": {
    "id": 2
  },
  "publicador": "{id:2,nombre:'email'}",
  "quierenAdoptar": [
    {
      "id": 1
    }
  ],
  "raza": {
    "id": 1
  },
  "requiereCuidadosEspeciales": false,
  "sexo": {
    "id": 1
  },
  "tamanio": {
    "id": 1
  },
  "tipoPublicacion": 1,
  "vacunasAlDia": {
    "id": 1
  },
  "videoLink": " ",
  "distancia": 0.0,
  "publicadorNombre": "email",
  "publicadorId": 2,
  "direccion":""
}
```

# Cancelar Publicacion

* Uri: */api/publicacion/delete*
* Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<int\> (id de la publicación)

## Devuelve

* Estado: 204 NO CONTENT Si salio todo bien

**NO valida que el que cancela sea el mismo que la publica**


