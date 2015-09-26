# Registración

* Url: */api/usuario*
* Method: **POST**

## Parámetros:

* facebookId = \<int\>
* telefono = \<string\>
* direccion = \<string\>

### Parámetros optativos (Por Defecto):

* username = \<string\> ("NEWBIE\<id\>")
* latitud = \<int\> (0)
* longitud = \<int\> (0)
* autoPublicar = \<boolean\> (false)
* ofreceTransito = \<boolean\> (false)

## Devuelve

* Estado: 201 CREATED
* Usuario completo con Token en JSON 

### Ejemplo:  
```JSON
{
	  "class": "server.Usuario",
	  "id": 3,
	  "activo": true,
	  "autoPublicar": false,
          "ofreceTransito": false,
	  "direccion": "paseo colon 850",
	  "email": null,
	  "facebookId": 44654654564654,
	  "latitud": 0,
	  "longitud": 0,
	  "password": null,
	  "telefono": "45544849",
	  "token": "D9EKBP7M2IFPODH",
	  "username": "diego"
}
```

# Login FB

* Url: */api/usuario/login*
* Method: **POST**

## Parámetros:

* facebookId = \<int\>

## Devuelve

* Estado: 200 Ok
* Usuario completo con token en JSON

### Ejemplo:
```JSON
{
    "class": "server.Usuario",
    "id": 1,
    "activo": true,
    "autoPublicar": false,
    "ofreceTransito": false,
    "direccion": "Paseo Colon 850",
    "email": null,
    "facebookId": 1156897635,
    "latitud": 0,
    "longitud": 0,
    "password": null,
    "telefono": "112345600",
    "token": "JIN047TL4WZ1W33",
    "username": "diegomeller"
}
```

Si el usuario esta inactivo devuelve el estado **401 UNAUTHORIZED**

# Logout

* Url: */api/usuario/logout*
* Method: **DELETE**

## Parametros

* token = \<string\>

## Devuelve

* Estado: 200 OK

Si el token no es correcto devuelve el estado **404 NOT FOUND**