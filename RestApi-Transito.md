# Ofrecer Transito

Uri: */api/publicacion/ofrezcoTransito*  
Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<id\>

## Devuelve

Estado 200 OK si esta todo bien

### Estados Incorrectos

* **403 FORBIDDEN** Si el token corresponde con el usuario que publico
* **404 NOT_FOUND** Si la publicacion no existe
* **405 METHOD_NOT_ALLOWED** Si el usuario ya ofrecio transito

# Cancelar Transito

Uri: */api/publicacion/cancelarTransito*  
Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<id\>

## Devuelve

Estado 200 OK si esta todo bien

### Estados Incorrectos

* **403 FORBIDDEN** Si el token corresponde con el usuario que publico
* **404 NOT_FOUND** Si la publicacion no existe
* **405 METHOD_NOT_ALLOWED** Si el usuario no ofrecio transito

# Concretar Transito

Uri: */api/publicacion/concretarTransito*  
Method: **POST**

## Parámetros

* token=\<string\>
* publicacion=\<id\>
* ofrecioTransito=\<id\> (del usuario que ofrecio transito y se le va a dar el transito)

## Devuelve

Estado 200 OK si esta todo bien

### Estados Incorrectos

* **400 BAD_REQUEST** Si no existe el usuario con el id de ofrecioTransito
* **401 UNAUTHORIZED** Si no es su publicacion (token)
* **403 FORBIDDEN** Si no existe ofrecioTransito en la lista de los que ofrecen
* **404 NOT_FOUND** Si la publicacion no existe
