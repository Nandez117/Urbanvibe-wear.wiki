# Guía de Estilo de Programación (Laravel Pint)

Para asegurar que todo el equipo comparta el mismo estilo de formateo, estructura y legibilidad (que el código "respire"), usaremos la herramienta **Laravel Pint** como nuestro estándar oficial.

### ¿Cómo se usa en este proyecto?
1. **Instalación:** Laravel Pint ya viene incluido por defecto en Laravel. No necesitas configuraciones adicionales.
2. **Uso Obligatorio:** Antes de ejecutar un `git commit`, cada desarrollador DEBE ejecutar en su terminal el siguiente comando:
   `./vendor/bin/pint` o `php artisan pint`
3. **Validación:** El comando formateará el código automáticamente (arreglará espacios, saltos de línea, comillas, etc.).
4. **Regla de Pull Requests:** Si un compañero envía un *Pull Request* que no cumpla con los estándares visuales (porque olvidó usar Pint), el PR será rechazado y deberá correr el comando localmente antes de volver a solicitar la integración.
