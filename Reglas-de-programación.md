# Reglas y Estándares de Programación

El incumplimiento de estas normas conlleva penalizaciones en la evaluación. Si se enviaa código que rompa estas reglas, el Pull Request será rechazado y se remitirá a la documentación.

## 1. Reglas para Rutas
- **Responsabilidad Exclusiva:** Toda ruta debe estar asociada a un controlador. Queda estrictamente prohibido incluir lógica de negocio, closures o validaciones dentro del archivo de rutas.
- **Formato:** Se debe utilizar el formato *String-based reference* para definir rutas.

## 2. Reglas para Controladores
- **Cero Validaciones:** Nunca hacer validaciones en el controlador. Usar *Form Requests* para mantener el código DRY.
- **Tipado y Retorno:** Obligatorio tipar parámetros. El tipo de retorno va después de la función (ej. `public function show(string $id): View`).
- **Cero "Route Model Binding":** No inyectar el modelo completo en la función, recibe el ID como `$id` string.
- **Paso a vistas:** Usar única y exclusivamente `$viewData` (arreglo asociativo) para enviar variables a la vista. No usar la función `compact()`.
- **Idioma:** 100% en inglés, sin mezclar español.
- **No hacer un "echo" o "die/dd"** en un controlador final que se vaya a subir a producción.

## 3. Reglas para Modelos
- **Encapsulamiento estricto:** Todos los atributos del modelo deben estar declarados en privado (`private`). 
- **Tipado Estricto y Retornos:** Es obligatorio definir el tipo de dato de los parámetros recibidos en los setters y el tipo de retorno en los getters (ej. `public function getId(): int`)."
- **Accesores:** Obligatorio el uso de métodos `getters()` y `setters()`. Nada de acceder a `$modelo->atributo` directamente.
- **Migraciones:** Todo cambio en la BD se hace usando archivos de *migrations*. Prohibido usar sentencias SQL crudas si existe una forma con Eloquent.

## 4. Reglas para Vistas (Blade)
- **Extensión:** Toda vista debe extender del layout principal (usualmente `app.blade.php`).
- **Archivos:** Todas las vistas deben llevar la extensión `.blade.php`.
- **PHP Puro:** Nunca abrir ni cierrar etiquetas de php puro (`<?php ?>`) dentro de las vistas. Usar las directivas de Blade (`@if`, `@foreach`, etc.).
