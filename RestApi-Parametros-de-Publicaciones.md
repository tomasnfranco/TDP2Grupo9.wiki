# General
**Todas reciben como parametro el token, todas son llamadas con GET**

# Todos los Atributos en una sola llamada
## Url /api/publicacion/atributos
## Devuelve
```JSON
{
  "castrado": [
    {
      "class": "server.Castrado",
      "id": 1,
      "tipo": "Si"
    },
    {
      "class": "server.Castrado",
      "id": 2,
      "tipo": "No"
    },
    {
      "class": "server.Castrado",
      "id": 3,
      "tipo": "Desconocido"
    }
  ],
  "color": [
    {
      "class": "server.Color",
      "id": 1,
      "nombre": "Apricot"
    },
    {
      "class": "server.Color",
      "id": 2,
      "nombre": "Atigrado"
    },
    {
      "class": "server.Color",
      "id": 3,
      "nombre": "Beige"
    },
    {
      "class": "server.Color",
      "id": 4,
      "nombre": "Blanco"
    },
    {
      "class": "server.Color",
      "id": 5,
      "nombre": "Canela"
    },
    {
      "class": "server.Color",
      "id": 6,
      "nombre": "Fuego"
    },
    {
      "class": "server.Color",
      "id": 7,
      "nombre": "Gris"
    },
    {
      "class": "server.Color",
      "id": 8,
      "nombre": "Marrón"
    },
    {
      "class": "server.Color",
      "id": 9,
      "nombre": "Naranja"
    },
    {
      "class": "server.Color",
      "id": 10,
      "nombre": "Negro"
    },
    {
      "class": "server.Color",
      "id": 11,
      "nombre": "Sal y pimienta"
    },
    {
      "class": "server.Color",
      "id": 12,
      "nombre": "Te"
    },
    {
      "class": "server.Color",
      "id": 13,
      "nombre": "Tricolor"
    },
    {
      "class": "server.Color",
      "id": 14,
      "nombre": "Otro"
    }
  ],
  "compatibleCon": [
    {
      "class": "server.CompatibleCon",
      "id": 1,
      "compatibleCon": "Niños"
    },
    {
      "class": "server.CompatibleCon",
      "id": 2,
      "compatibleCon": "Otras Mascotas"
    }
  ],
  "edad": [
    {
      "class": "server.Edad",
      "id": 1,
      "nombre": "Cachorro (hasta 1 año)"
    },
    {
      "class": "server.Edad",
      "id": 2,
      "nombre": "Adulto joven (de 2 a 4 años)"
    },
    {
      "class": "server.Edad",
      "id": 3,
      "nombre": "Adulto (de 5 a 9 años)"
    },
    {
      "class": "server.Edad",
      "id": 4,
      "nombre": "Viejitos (+ de 10 años)"
    },
    {
      "class": "server.Edad",
      "id": 5,
      "nombre": "Desconocido"
    }
  ],
  "energia": [
    {
      "class": "server.Energia",
      "id": 1,
      "tipo": "Muy enérgico"
    },
    {
      "class": "server.Energia",
      "id": 2,
      "tipo": "Enérgico"
    },
    {
      "class": "server.Energia",
      "id": 3,
      "tipo": "Adicto a la televisión"
    },
    {
      "class": "server.Energia",
      "id": 4,
      "tipo": "No aplica"
    }
  ],
  "especie": [
    {
      "class": "server.Especie",
      "id": 1,
      "tipo": "Perro"
    },
    {
      "class": "server.Especie",
      "id": 2,
      "tipo": "Gato"
    }
  ],
  "papelesAlDia": [
    {
      "class": "server.PapelesAlDia",
      "id": 1,
      "tipo": "Si"
    },
    {
      "class": "server.PapelesAlDia",
      "id": 2,
      "tipo": "No"
    },
    {
      "class": "server.PapelesAlDia",
      "id": 3,
      "tipo": "No Aplica"
    }
  ],
  "proteccion": [
    {
      "class": "server.Proteccion",
      "id": 1,
      "tipo": "Guardián"
    },
    {
      "class": "server.Proteccion",
      "id": 2,
      "tipo": "Algo protector"
    },
    {
      "class": "server.Proteccion",
      "id": 3,
      "tipo": "Poco o nada protector"
    },
    {
      "class": "server.Proteccion",
      "id": 4,
      "tipo": "No aplica"
    }
  ],
  "sexo": [
    {
      "class": "server.Sexo",
      "id": 1,
      "tipo": "Macho"
    },
    {
      "class": "server.Sexo",
      "id": 2,
      "tipo": "Hembra"
    },
    {
      "class": "server.Sexo",
      "id": 3,
      "tipo": "Desconocido"
    }
  ],
  "tamanio": [
    {
      "class": "server.Tamanio",
      "id": 1,
      "tipo": "Chico"
    },
    {
      "class": "server.Tamanio",
      "id": 2,
      "tipo": "Mediano"
    },
    {
      "class": "server.Tamanio",
      "id": 3,
      "tipo": "Grande"
    }
  ],
  "vacunasAlDia": [
    {
      "class": "server.VacunasAlDia",
      "id": 1,
      "tipo": "Si"
    },
    {
      "class": "server.VacunasAlDia",
      "id": 2,
      "tipo": "No"
    },
    {
      "class": "server.VacunasAlDia",
      "id": 3,
      "tipo": "Desconocido"
    }
  ]
}
```

# Castrado
## Url /api/castrado
## Devuelve
```JSON
[
  {
    "class": "server.Castrado",
    "id": 1,
    "tipo": "Si"
  },
  {
    "class": "server.Castrado",
    "id": 2,
    "tipo": "No"
  },
  {
    "class": "server.Castrado",
    "id": 3,
    "tipo": "Desconocido"
  }
]
```

# Color
## Url /api/color
## Devuelve
```JSON
[
  {
    "class": "server.Color",
    "id": 1,
    "nombre": "Apricot"
  },
  {
    "class": "server.Color",
    "id": 2,
    "nombre": "Atigrado"
  },
  {
    "class": "server.Color",
    "id": 3,
    "nombre": "Beige"
  },
  {
    "class": "server.Color",
    "id": 4,
    "nombre": "Blanco"
  },
  {
    "class": "server.Color",
    "id": 5,
    "nombre": "Canela"
  },
  {
    "class": "server.Color",
    "id": 6,
    "nombre": "Fuego"
  },
  {
    "class": "server.Color",
    "id": 7,
    "nombre": "Gris"
  },
  {
    "class": "server.Color",
    "id": 8,
    "nombre": "Marrón"
  },
  {
    "class": "server.Color",
    "id": 9,
    "nombre": "Naranja"
  },
  {
    "class": "server.Color",
    "id": 10,
    "nombre": "Negro"
  }
]
```

# Compatible Con
## Url /api/compatibleCon
## Devuelve
```JSON
[
  {
    "class": "server.CompatibleCon",
    "id": 1,
    "compatibleCon": "Niños"
  },
  {
    "class": "server.CompatibleCon",
    "id": 2,
    "compatibleCon": "Otras Mascotas"
  }
]
```
# Edad
## Url /api/edad
## Devuelve
```JSON
[
  {
    "class": "server.Edad",
    "id": 1,
    "nombre": "Cachorro (hasta 1 año)"
  },
  {
    "class": "server.Edad",
    "id": 2,
    "nombre": "Adulto joven (de 2 a 4 años)"
  },
  {
    "class": "server.Edad",
    "id": 3,
    "nombre": "Adulto (de 5 a 9 años)"
  },
  {
    "class": "server.Edad",
    "id": 4,
    "nombre": "Viejitos (+ de 10 años)"
  },
  {
    "class": "server.Edad",
    "id": 5,
    "nombre": "Desconocido"
  }
]
```

# Energia
## Url /api/energia
## Devuelve
```JSON
[
  {
    "class": "server.Energia",
    "id": 1,
    "tipo": "Muy enérgico"
  },
  {
    "class": "server.Energia",
    "id": 2,
    "tipo": "Enérgico"
  },
  {
    "class": "server.Energia",
    "id": 3,
    "tipo": "Adicto a la televisión"
  },
  {
    "class": "server.Energia",
    "id": 4,
    "tipo": "No aplica"
  }
]
```

# Especie
## Url /api/especie
## Devuelve
```JSON
[
  {
    "class": "server.Especie",
    "id": 1,
    "tipo": "Perro"
  },
  {
    "class": "server.Especie",
    "id": 2,
    "tipo": "Gato"
  }
]
```

# Papeles al día
## Url /api/papelesAlDia
## Devuelve
```JSON
[
  {
    "class": "server.PapelesAlDia",
    "id": 1,
    "tipo": "Si"
  },
  {
    "class": "server.PapelesAlDia",
    "id": 2,
    "tipo": "No"
  },
  {
    "class": "server.PapelesAlDia",
    "id": 3,
    "tipo": "No Aplica"
  }
]
```

# Protección
## Url /api/proteccion
## Devuelve
```JSON
[
  {
    "class": "server.Proteccion",
    "id": 1,
    "tipo": "Guardián"
  },
  {
    "class": "server.Proteccion",
    "id": 2,
    "tipo": "Algo protector"
  },
  {
    "class": "server.Proteccion",
    "id": 3,
    "tipo": "Poco o nada protector"
  },
  {
    "class": "server.Proteccion",
    "id": 4,
    "tipo": "No aplica"
  }
]
```

# Sexo
## Url /api/sexo
## Devuelve
```JSON
[
  {
    "class": "server.Sexo",
    "id": 1,
    "tipo": "Macho"
  },
  {
    "class": "server.Sexo",
    "id": 2,
    "tipo": "Hembra"
  },
  {
    "class": "server.Sexo",
    "id": 3,
    "tipo": "Desconocido"
  }
]
```

# Tamaño
## Url /api/tamanio
## Devuelve
```JSON
[
  {
    "class": "server.Tamanio",
    "id": 1,
    "tipo": "Chico"
  },
  {
    "class": "server.Tamanio",
    "id": 2,
    "tipo": "Mediano"
  },
  {
    "class": "server.Tamanio",
    "id": 3,
    "tipo": "Grande"
  }
]
```

# Vacunas al día
## Url /api/vacunasAlDia
## Devuelve
```JSON
[
  {
    "class": "server.VacunasAlDia",
    "id": 1,
    "tipo": "Si"
  },
  {
    "class": "server.VacunasAlDia",
    "id": 2,
    "tipo": "No"
  },
  {
    "class": "server.VacunasAlDia",
    "id": 3,
    "tipo": "Desconocido"
  }
]
```