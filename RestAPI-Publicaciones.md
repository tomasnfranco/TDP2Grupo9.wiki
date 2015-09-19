# Tipo de Publicaciones

1) Publicación de Mascota en Adopción

# Publicar Mascota en Adopción

* Uri: /api/publicacion
* Method: **POST**

## Parámetros

* color
* castrado
* especie
* compatibleCon
* edad
* energia
* papelesAlDia
* proteccion
* sexo
* tamanio
* vacunasAlDIa
* token

### Parámetros optativos

* tipoPublicacion=1 (default)
* nombreMascota=<string>
* condiciones=<string>
* requiereCuidadosEspeciales=<boolean> (default false)
* necesitaTransito=<boolean> (default false)
* videoLink=<string>
* latitud=<double> (default 0)
* longitud=<double> (default 0)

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