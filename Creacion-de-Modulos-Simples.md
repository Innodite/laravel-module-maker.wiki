# 🚀 Creación de Módulos Simples

Cuando necesitas crear un módulo rápidamente con un solo componente principal, puedes usar el comando innodite:make-module. Este comando genera una estructura completa que te permite tener todo lo necesario para tu componente desde el primer momento.

✍️ El Comando Base

El comando funciona de manera intuitiva. Simplemente proporcionas el nombre del módulo y el paquete se encarga de crear un conjunto de archivos para un único componente con ese mismo nombre.

## Sintaxis del comando:

`php artisan innodite:make-module <NombreDelModulo>`

Por ejemplo, si necesitas un módulo para gestionar publicaciones (Posts), simplemente ejecutas:

`php artisan innodite:make-module Post`

Al ejecutar este comando, el paquete generará una estructura modular completa para Post, incluyendo los siguientes archivos esenciales en la carpeta del módulo:

Estructura generada:

```
Modules/
└── Post/
    ├── config/
    ├── Http/
    │   ├── Controllers/PostController.php
    │   └── Requests/PostRequest.php
    ├── Models/Post.php
    ├── Services/
    │   ├── Contracts/PostServiceInterface.php
    │   └── PostService.php
    ├── Repositories/
    │   ├── Contracts/PostRepositoryInterface.php
    │   └── PostRepository.php
    ├── Providers/PostServiceProvider.php
    ├── Database/
    │   ├── Migrations/202X_XX_XX_XXXXXX_create_posts_table.php
    │   ├── Seeders/PostSeeder.php
    │   └── Factories/PostFactory.php
    ├── routes/api.php
    ├── routes/web.php
    ├── resources/views/
    ├── resources/lang/
    └── Tests/Unit/PostTest.php
```

## ✅ ¿Cuándo Usar esta Opción?

Esta forma de usar el comando es ideal para:

* Empezar rápidamente un nuevo módulo.

* Módulos que solo necesitan una entidad central (ej. Products, Users, Categories).

* Generar una base sólida para un componente que luego podrás expandir manualmente.