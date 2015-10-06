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

## Devuelve

* Estado: 201 CREATED
* Publicación completa en JSON 

### Ejemplo:  
```JSON
{
  "class": "server.Publicacion",
  "id": 1,
  "activa": true,
  "castrado": {
    "class": "server.Castrado",
    "id": 1
  },
  "color": {
    "class": "server.Color",
    "id": 1
  },
  "compatibleCon": {
    "class": "server.CompatibleCon",
    "id": 1
  },
  "condiciones": " ",
  "edad": {
    "class": "server.Edad",
    "id": 1
  },
  "energia": {
    "class": "server.Energia",
    "id": 2
  },
  "especie": {
    "class": "server.Especie",
    "id": 1
  },
  "fechaPublicacion": "2015-09-19T19:29:05Z",
  "fotos": null,
  "latitud": 0.0,
  "longitud": 0.0,
  "necesitaTransito": false,
  "nombreMascota": " ",
  "papelesAlDia": {
    "class": "server.PapelesAlDia",
    "id": 3
  },
  "proteccion": {
    "class": "server.Proteccion",
    "id": 1
  },
  "publicador": {
    "class": "server.Usuario",
    "id": 1
  },
  "requiereCuidadosEspeciales": false,
  "sexo": {
    "class": "server.Sexo",
    "id": 1
  },
  "tamanio": {
    "class": "server.Tamanio",
    "id": 1
  },
  "tipoPublicacion": 1,
  "vacunasAlDia": {
    "class": "server.VacunasAlDia",
    "id": 1
  },
  "videoLink": " "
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
    "publicador": "email",
    "distancia": 4.407217142675198,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "otto",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-03T19:25:56Z"
  },
  {
    "id": 3,
    "publicador": "email",
    "distancia": 6.966447993744197,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "panchita tiene pelos largos blancos y sucios por estar en el patio",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-02T19:25:56Z"
  },
  {
    "id": 1,
    "publicador": "email",
    "distancia": 10.82365210130203,
    "foto": "",
    "necesitaTransito": false,
    "nombreMascota": "bobby",
    "requiereCuidadosEspeciales": false,
    "condiciones": "",
    "fecha": "2015-10-04T19:25:55Z"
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
* Publicaciones reducida en JSON (id, foto (en base64 si tiene trae la primera de la publicación sino vacío),  nombre de la mascota y fecha de la publicación)

### Ejemplo:  
```JSON
[
  {
    "id": 2,
    "foto": "",
    "nombreMascota": "otto",
    "fecha": "2015-10-01T19:18:50Z",

  }
]
```

# Mis Adopciones

* Uri: */api/publicacion/misAdopciones*
* Method: **GET**

## Parámetros

* token=\<string\>

### Parámetros optativos

#### Configuración de la busqueda

* max=\<int\> (si no se manda trae todos)
* offset=\<int\> (trae a partir del registro que se pasa, default 0)


## Devuelve

* Estado: 200 OK
* Publicaciones reducida en JSON (id, foto (en base64 si tiene trae la primera de la publicación sino vacío),  nombre de la mascota y el nombre del publicador)

### Ejemplo:  
```JSON
[
  {
    "id": 4,
    "publicador": "diegomeller",
    "foto": "",
    "nombreMascota": "asd"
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