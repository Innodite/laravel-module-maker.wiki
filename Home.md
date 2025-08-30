# 👋 Bienvenido a la Wiki

Este es el hogar de la documentación completa para el paquete Laravel Module Maker.

Laravel Module Maker es una herramienta poderosa para desarrolladores que buscan generar módulos, componentes y estructuras de código de forma rápida, limpia y profesional, siguiendo las mejores prácticas de desarrollo en Laravel.

## 🚀 Características Destacadas

* Generación de Módulos Limpios: Crea una estructura de módulo completa con todos los componentes esenciales (Modelo, Controlador, Repositorio, etc.) listos para ser personalizados.

* Generación Dinámica con JSON: Define la estructura de tu módulo, sus modelos, atributos y relaciones usando un simple archivo de configuración JSON.

* Añadir Componentes Individuales: Añade rápidamente componentes específicos (como un nuevo modelo o servicio) a un módulo ya existente.

* Stubs Personalizables: Modifica las plantillas de código (stubs) para adaptar el paquete a tus propias convenciones de codificación.

## ⚡Comienzo Rápido

Sigue estos sencillos pasos para instalar y configurar el paquete en tu proyecto Laravel.

## 🛠️Paso 1: Instalación vía Composer

Abre tu terminal y ejecuta el siguiente comando en la raíz de tu proyecto:

`composer require innodite/laravel-module-maker`

## ⚙️Paso 2: Configuración del Paquete

Una vez que has instalado el paquete a través de Composer, el primer paso es ejecutar el comando de configuración inicial. Este comando prepara tu proyecto para el uso del paquete.

`php artisan innodite:module-setup`

- Modificar el composer.json y agregar esta linea 

`"autoload": {
        "psr-4": {
            "Modules\\": "Modules/"
        }
    },`

## ¿Qué hace este comando?

Al ejecutarlo, se creará un nuevo directorio llamado module-maker-config dentro de tu carpeta Modules. Dentro de este directorio, encontrarás:

* Stubs del paquete: Plantillas que el paquete utiliza para generar modelos, controladores, migraciones, etc. Puedes modificar estos archivos para personalizar la estructura del código generado.

* Archivos JSON de ejemplo: Archivos de configuración de ejemplo que te servirán como guía para crear tus propios JSON.

## 📚Explora la Documentación

Ahora que el paquete está instalado y configurado, te invitamos a explorar las otras secciones de esta wiki para descubrir todo su potencial:

* [Creacion de Modulos Simples](https://github.com/Innodite/laravel-module-maker/wiki/Creacion-de-Modulos-Simples): Aprende a crear modulos simples

* [Creación de Módulos Dinámicos con JSON](https://github.com/Innodite/laravel-module-maker/wiki/Creacion-de-Modulos-Dinamicos-con-JSON): Aprende a crear módulos complejos usando archivos JSON.

* [Estructura del JSON para Creacion de Modulos Dinamicos](https://github.com/Innodite/laravel-module-maker/wiki/Estructura-del-JSON-para-M%C3%B3dulos-Din%C3%A1micos): Revisa que otros tipos de datos soporta y cual es su estructura

* [Creación de Componentes Individuales]: Descubre cómo añadir componentes específicos a módulos existentes.

* [Personalización]: Aprende a modificar las plantillas de código para que se adapten a tu estilo.

* [Referencia de Comandos]: Una lista completa de todos los comandos disponibles.