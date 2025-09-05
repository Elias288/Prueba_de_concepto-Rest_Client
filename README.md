# Prueba de concepto - Rest Client

[![Static Badge](https://img.shields.io/badge/HTTP%20files%20-%20docs%20-%20%2382BB5D)](https://github.com/Huachao/vscode-restclient)

Manejo de curls mediante archivos `.HTTP` en reemplazo de postman.

**Índice**

- [Prueba de concepto - Rest Client](#prueba-de-concepto---rest-client)
  - [Configuración inicial](#configuración-inicial)
  - [Variables de entorno](#variables-de-entorno)
    - [Públicas](#públicas)
    - [Secretas](#secretas)
  - [Uso de resultados](#uso-de-resultados)
  - [External links](#external-links)

## Configuración inicial

1. Para comenzar la configuración de la zona de trabajo es necesario contar con un archivo `.env` con las variables secretas (usuario, token), para eso se dejó el archivo [.template.env](.template.env).

2. Instalación de la extención [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) en el `visual studio code`.

3. Seleción del ambiente configurado en el archivo [settings.json](.vscode/settings.json) con la combinación `ctrl + alt + E`.

## Variables de entorno

Existen 2 tipo de variables de entorno públicas y secretas:

- Públicas: se guardan en el archivo [.vscode/settings.json](.vscode/settings.json).
- Secretas: se guadan en el archivo [.env](.env).

```json
/* Ejemplo .vscode/settings.json */
{
   "rest-client.environmentVariables": {
        "$shared": {
            "version": "v1",
        },
        "dev": {
            "url": "URL_DEV",
            "env": "dev",
            "token": "DEV_TOKEN",
        },
        "stg": {
            "url": "URL_STG",
            "env": "stg",
            "token": "STG_TOKEN"
        }
    }
}
```

```sh
# Ejemplo .env
URL_DEV="..."
STG_TOKEN="..."
```

### Públicas

Para usar las **Públicas** desde cualquier archivo `.http` se escribe el nombre de la variable entre `{{}}`.

```http
{{version}}
```

### Secretas

Para usar las **Secretas** hay 2 opciones, se guarda en una variable pública y se llama agregando `{{$dotenv %<variableName>}}`

```http
{{$dotenv %url}}
```

o se llama directamente desde el archivo `.http` `{{$dotenv <variableName>}}`

```http
{{$dotenv URL_DEV}}
```

## Uso de resultados

Si al ejecutar una consulta `REST` se quiere usar el resultado de la misma se puede hacer en un mismo archivo `.http` evitando tener que copiar y pegar resultados.

Para eso es necesario agregar un nombre a la consulta:

```http
# @name nombre_consulta
GET ...

@resultado = {{nombre_consulta.response.body.<value>}}
```

Esto nos guardará el resultado dentro del objeto body en la variable `@resultado`, que permitirá a la siguiente consulta `REST` utilizarla.

## External links

- [Microsoft learn](https://learn.microsoft.com/en-us/aspnet/core/test/http-files?view=aspnetcore-9.0)
- [Code With Andrea](https://codewithandrea.com/tips/rest-client-vscode/)
- [Tutorial - Cómo Usar REST Client ](https://www.youtube.com/watch?v=_IAuJfkyz3I&list=TLPQMDQwOTIwMjU1WzWGeXdSgA&index=2)
