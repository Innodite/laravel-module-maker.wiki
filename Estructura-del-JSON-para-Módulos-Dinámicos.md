# 📄 Guía Definitiva para Módulos Dinámicos en Laravel con JSON

Esta guía te permite definir módulos completos en Laravel usando un archivo JSON estructurado, compatible con laravel-module-maker. Ideal para generar modelos, migraciones, controladores, Requests, factorías y más, todo desde una sola fuente de verdad reproducible.

## 🧩 1. Estructura General del Archivo

El archivo JSON debe contener un objeto raíz con dos claves principales:

"module_name": Nombre del módulo (ej. "Blog"). Se usará para nombrar carpetas, clases y archivos generados.

"components": Array de entidades que representan modelos completos. Cada componente genera su modelo, migración, controlador, Request, factory, etc.

Ejemplo básico:

``` json
{
  "module_name": "Blog",
  "components": []
}
```

## 🧱 2. Componentes del Módulo

Cada objeto dentro de "components" representa una entidad del sistema. Debe incluir:

"name": Nombre del modelo (ej. "Post").

"table": Nombre de la tabla en la base de datos.

"attributes": Array de columnas que definen la estructura de la tabla.

"indexes" (opcional): Array de índices para optimizar consultas.

"relations" (opcional): Array de relaciones de Eloquent.

Ejemplo:
``` json
{
  "name": "Post",
  "table": "posts",
  "attributes": [],
  "indexes": [],
  "relations": []
}
```
## 🧬 3. Atributos: Tipos de Datos y Modificadores

El array "attributes" es el corazón de la configuración, donde cada objeto define una columna de la tabla. El generador valida cada atributo para asegurarse de que sea compatible con el tipo de dato seleccionado.

## 🔤 3.1. Texto y Tipos Especiales
Estos tipos de datos almacenan texto y otros identificadores.

| Tipo de Dato | Propiedades Requeridas | Propiedades Opcionales | Ejemplo JSON |
|--------------|------------------------|-------------------------|--------------|
| string       | name, type             | length, nullable, unique, default, after | `{"name": "title", "type": "string", "length": 255}` |
| text         | name, type             | nullable, default, after | `{"name": "body", "type": "text", "nullable": true}` |
| char         | name, type             | length, nullable, unique, default, after | `{"name": "code", "type": "char", "length": 5}` |
| uuid         | name, type             | nullable, unique, default, after | `{"name": "uuid", "type": "uuid", "unique": true}` |
| json, jsonb  | name, type             | nullable, default, after | `{"name": "data", "type": "json"}` |
| enum         | name, type, options    | nullable, default, after | `{"name": "status", "type": "enum", "options": ["pending", "active"]}` |

## 🔢 3.2. Números
Estos tipos de datos almacenan valores numéricos, incluyendo enteros y decimales.

| Tipo de Dato | Propiedades Requeridas | Propiedades Opcionales | Ejemplo JSON |
|--------------|------------------------|-------------------------|--------------|
| integer | name, type | nullable, unique, default, after | `{"name": "views", "type": "integer", "default": 0}` |
| tinyInteger, smallInteger, mediumInteger, bigInteger | name, type | nullable, unique, default, after | `{"name": "user_id", "type": "bigInteger"}` |
| unsignedBigInteger | name, type | nullable, unique, default, after | `{"name": "post_id", "type": "unsignedBigInteger"}` |
| decimal, double, float | name, type, total, places | nullable, unique, default, after | `{"name": "price", "type": "decimal", "total": 8, "places": 2}` |
| boolean | name, type | nullable, default, after | `{"name": "is_active", "type": "boolean", "default": false}` |


## 📅 3.3. Fechas y Tiempos
Estos tipos de datos almacenan valores de fecha y hora.
| Tipo de Dato | Propiedades Requeridas | Propiedades Opcionales | Ejemplo JSON |
|--------------|------------------------|-------------------------|--------------|
| timestamp    | name, type             | nullable, default, after | `{"name": "published_at", "type": "timestamp"}` |
| date         | name, type             | nullable, default, after | `{"name": "event_date", "type": "date"}` |
| dateTime     | name, type             | nullable, default, after | `{"name": "start_date", "type": "dateTime"}` |
| time         | name, type             | nullable, default, after | `{"name": "start_time", "type": "time"}` |
| year         | name, type             | nullable, default, after | `{"name": "year_of_release", "type": "year"}` |



## 🔗 3.4. Relaciones (Claves Foráneas)
Define las relaciones entre tus tablas. Existen dos formas de hacerlo.
| Tipo de Dato | Propiedades Requeridas | Propiedades Opcionales | Ejemplo JSON |
|--------------|------------------------|-------------------------|--------------|
| foreignId    | name, type, on         | onDelete, onUpdate, nullable, after | `{"name": "post_id", "type": "foreignId", "on": "posts", "onDelete": "cascade"}` |
| foreign      | name, type, references, on | onDelete, onUpdate, nullable, after | `{"name": "author_id", "type": "foreign", "references": "id", "on": "users"}` |



## 🛠️ 3.5. Helpers Comunes
Estos tipos de datos especiales simplifican la definición de columnas comunes.
| Tipo de Dato       | Descripción |
|--------------------|-------------|
| id, bigIncrements, increments | Clave primaria autoincremental. Si no se define, se añade `id()` por defecto. |
| timestamps, softDeletes, softDeletesTz | Columnas `created_at`, `updated_at` y borrado suave. Se añaden automáticamente si no se incluyen. |
| morphs, nullableMorphs | Relaciones polimórficas. |

⚠️ Si no defines id o timestamps, el generador los añadirá automáticamente.

## 4. Definición de Índices

El nodo "indexes" es un array opcional para crear índices en tus tablas y optimizar las consultas.

* "columns": (string o array) El nombre de una columna o un array de nombres para un índice compuesto.

* "type": (string) El tipo de índice. Valores comunes: "index", "unique", "primary", "fulltext" o "spatial".

Ejemplo:
``` json
"indexes": [
  { "columns": "user_id", "type": "index" },
  { "columns": ["first_name", "last_name"], "type": "index" }
]
```

## 5. Definición de Relaciones

El nodo "relations" es un array opcional para definir las relaciones de Eloquent en el modelo. Cada objeto de relación debe contener:

* name: El nombre del método de la relación (ej. "user", "comments").

* type: El tipo de relación de Eloquent (ej. "belongsTo", "hasMany", "morphOne").

* model: El nombre del modelo relacionado. (No requerido para relaciones polimórficas).

Propiedades Opcionales para Relaciones No Convencionales

Para los casos en que los nombres de las columnas no siguen las convenciones de Laravel, puedes usar las siguientes propiedades opcionales para personalizar la relación:

* foreignKey: El nombre de la clave foránea en la tabla del modelo actual.

* localKey: La clave local en el modelo actual. Se usa en relaciones como hasOne, hasMany o belongsToMany.

* ownerKey: La clave primaria en el modelo padre. Se usa en relaciones como belongsTo o hasOne.

Propiedades opcionales
| Tipo de Relación         | Propiedades Opcionales                    | Descripción                                                                 |
|--------------------------|-------------------------------------------|------------------------------------------------------------------------------|
| `belongsTo`, `hasMany`, `hasOne` | `foreignKey`, `localKey`, `ownerKey`     | Claves para relaciones personalizadas.                                      |
| `morphOne`, `morphMany`  | `morphName`                               | Requerida para relaciones polimórficas. El nombre del par de columnas polimórficas (ej. `"imageable"`). |

``` json
"relations": [
  { "name": "user", "type": "belongsTo", "model": "User" },
  { "name": "comments", "type": "hasMany", "model": "Comment" },
  { "name": "image", "type": "morphOne", "model": "Image", "morphName": "imageable" }
]
```
## 🧪 6. Ejemplo Completo con Todos los Casos de Uso
``` json
{
  "module_name": "Blog",
  "components": [
    {
      "name": "Post",
      "table": "posts",
      "attributes": [
        { "name": "uuid", "type": "uuid", "unique": true },
        { "name": "title", "type": "string", "length": 255 },
        { "name": "slug", "type": "string", "unique": true },
        { "name": "body", "type": "text", "nullable": true },
        { "name": "user_id", "type": "foreignId", "on": "users", "onDelete": "cascade" },
        { "name": "status", "type": "enum", "options": ["draft", "published", "archived"], "default": "draft" },
        { "name": "meta", "type": "json" },
        { "name": "is_published", "type": "boolean", "default": false },
        { "name": "published_at", "type": "timestamp", "nullable": true }
      ],
      "indexes": [
        { "columns": "user_id", "type": "index" },
        { "columns": ["title", "slug"], "type": "index" }
      ],
      "relations": [
        { "name": "user", "type": "belongsTo", "model": "User" },
        { "name": "comments", "type": "hasMany", "model": "Comment" },
        { "name": "tags", "type": "morphToMany", "model": "Tag", "morphName": "taggable" }
      ]
    },
    {
      "name": "User",
      "table": "users",
      "attributes": [
        { "name": "username", "type": "string", "unique": true },
        { "name": "email", "type": "string", "unique": true },
        { "name": "password", "type": "string" },
        { "name": "user_unique_id", "type": "string", "length": 16, "unique": true }
      ],
      "relations": [
        { "name": "posts", "type": "hasMany", "model": "Post" },
        { "name": "profile", "type": "hasOne", "model": "Profile", "foreignKey": "user_unique_id", "localKey": "user_unique_id" }
      ]
    },
    {
      "name": "Profile",
      "table": "profiles",
      "attributes": [
        { "name": "bio", "type": "text" },
        { "name": "website", "type": "string", "nullable": true },
        { "name": "user_unique_id", "type": "string", "length": 16, "unique": true }
      ],
      "relations": [
        { "name": "user", "type": "belongsTo", "model": "User", "foreignKey": "user_unique_id", "ownerKey": "user_unique_id" }
      ]
    },
    {
      "name": "Comment",
      "table": "comments",
      "attributes": [
        { "name": "body", "type": "string" },
        { "name": "post_id", "type": "foreignId", "on": "posts", "onDelete": "cascade" },
        { "name": "commentable", "type": "morphs" }
      ],
      "relations": [
        { "name": "post", "type": "belongsTo", "model": "Post" },
        { "name": "commentable", "type": "morphTo" }
      ]
    },
    {
      "name": "Image",
      "table": "images",
      "attributes": [
        { "name": "url", "type": "string" },
        { "name": "imageable", "type": "morphs" }
      ],
      "relations": [
        { "name": "imageable", "type": "morphTo" }
      ]
    },
    {
      "name": "Tag",
      "table": "tags",
      "attributes": [
        { "name": "name", "type": "string", "unique": true }
      ],
      "relations": [
        { "name": "posts", "type": "morphToMany", "model": "Post", "morphName": "taggable" }
      ]
    }
  ]
}

```