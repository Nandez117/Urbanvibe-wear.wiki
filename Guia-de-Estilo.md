### Estandarización Automática (Laravel Pint)
Para asegurar que todo el equipo comparta el mismo estilo de formateo y adherencia a los estándares (como PSR-12), el proyecto utiliza **[Laravel Pint](https://laravel.com/docs/pint)**. Pint es un formateador de código de PHP estricto y sin configuración, construido sobre PHP-CS-Fixer, diseñado para mantener el código limpio y consistente (Que respire).

### ¿Cómo se usa en este proyecto?
1. **Instalación:** Laravel Pint ya viene incluido por defecto en Laravel. No necesitas configuraciones adicionales.
2. **Uso Obligatorio:** Antes de ejecutar un `git commit`, cada desarrollador DEBE ejecutar en su terminal el siguiente comando:
   `./vendor/bin/pint` o `php artisan pint`
3. **Validación:** El comando formateará el código automáticamente (arreglará espacios, saltos de línea, comillas, etc.).
4. **Regla de Pull Requests:** Si un compañero envía un *Pull Request* que no cumpla con los estándares visuales (porque olvidó usar Pint), el PR será rechazado y deberá correr el comando localmente antes de volver a solicitar la integración.

- **Revisión en Pull Requests:** Si un PR contiene problemas de formato que Pint podría haber corregido, el PR será rechazado y no será integrado en la rama `develop` hasta que el autor aplique la corrección.

