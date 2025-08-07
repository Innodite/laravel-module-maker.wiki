# ✨ Creación de Módulos Dinámicos con JSON

El comando `php artisan innodite:make-module` te permite generar módulos completos de manera automática usando un archivo de configuración JSON. La gran ventaja es que puedes construir la estructura de un módulo complejo con una sola línea de comando, en lugar de generar cada componente por separado. Esto elimina errores manuales y te da una visión clara de la arquitectura de tu módulo.

## ⚙️ El Archivo de Configuración JSON

* El verdadero poder del paquete reside en el nodo **components** dentro de tu archivo JSON.

* Este es un array que te permite definir uno o más objetos. 

* **La clave** es que por cada objeto que definas en este array, el paquete generará un conjunto completo de archivos, incluyendo su propio modelo, controlador, servicio, interfaces y migración correspondiente.

* Esto significa que con un solo archivo **JSON** y un solo comando, puedes generar la estructura completa para un módulo con múltiples partes interconectadas.

### 📝 Ejemplo Simple: Módulo de Blog con Posts y Comentarios

Este ejemplo demuestra cómo, en un solo comando, puedes crear dos componentes (Post y Comment) que interactúan entre sí.

```json
{
    "module_name": "Blog",
    "components": [
      {
        "name": "Post",
        "table": "posts",
        "attributes": [
          {
            "name": "title",
            "type": "string",
            "length": 255
          },
          {
            "name": "body",
            "type": "text"
          }
        ]
      },
      {
        "name": "Comment",
        "table": "comments",
        "attributes": [
          {
            "name": "body",
            "type": "string",
            "length": 500
          },
          {
            "name": "post_id",
            "type": "foreignId",
            "on": "posts",
            "onDelete": "cascade"
          }
        ]
      }
    ]
  }
```
### Comando de Ejecución:

`php artisan innodite:make-module Blog --config=blog.json`
