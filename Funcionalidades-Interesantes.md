# Funcionalidades Principales de Urbanvibe-wear

A continuacion se describen 5 funcionalidades destacadas e interesantes que han sido implementadas en el proyecto:

## 1. Sistema de Lista de Deseos (Wishlist)
Los usuarios registrados pueden interactuar con los productos de manera personalizada mediante la lista de deseos. Esta funcionalidad permite guardar productos que resultan de interes para una posible compra futura. El usuario puede visualizar su lista, revisar detalles de los productos guardados, eliminarlos si cambia de opinion, o trasladar todos los articulos directamente al proceso de compra (checkout) de forma rapida y sencilla con un solo clic.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/WishlistController.php`  
- **Linea exacta:** Arranca en la linea **15** (definicion de la clase) con metodos clave como `store()` (linea 30) y `checkout()` (linea 59).

<img width="1800" height="800" alt="image" src="https://github.com/user-attachments/assets/8cd8aa84-b498-43e4-bfc3-0de30d690017" />


## 2. Ordenamiento Avanzado y Filtros
El catalogo de productos cuenta con un sistema de busqueda y filtrado avanzado para mejorar la experiencia del usuario. Los clientes pueden filtrar los articulos por categoria especifica, seleccionar el rango de precios deseado y filtrar por caracteristicas particulares como talla. Ademas, el sistema permite ordenar dinamicamente los resultados encontrados segun relevancia o precio, lo que facilita encontrar la prenda perfecta rapidamente.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/ProductController.php`  
- **Linea exacta:** Arranca en la linea **18**, especificamente dentro del metodo `index(Request $request)` donde se procesan los parametros GET de filtrado y ordenamiento.

<img width="242" height="660" alt="image" src="https://github.com/user-attachments/assets/36e559bd-87f3-40d9-8233-660bd3581844" />

## 3. Alerta de Stock Bajo
El sistema cuenta con un mecanismo visual preventivo para informar a los usuarios sobre la disponibilidad del inventario en tiempo real. En la vista de detalles de cada producto, se evalua la cantidad de unidades disponibles (stock); si el producto esta agotado, el boton de compra se deshabilita automaticamente y se muestra una alerta visual en color rojo, evitando compras de articulos sin inventario.

**Implementacion:**  
- **Archivo:** `resources/views/product/show.blade.php`  
- **Linea exacta:** Arranca en la linea **37** (validacion de la etiqueta de stock) y continua en la linea **54** con la validacion condicional de Blade (`@if ($viewData['product']->getStock() > 0)`) para deshabilitar el boton de compra.

<img width="228" height="286" alt="image" src="https://github.com/user-attachments/assets/de458b69-7c2b-41c6-b003-66b1655deef6" />


## 4. Generacion y Descarga de Facturas en PDF
Una vez que un usuario completa exitosamente un pedido, el sistema genera de forma dinamica una factura detallada en formato PDF. Esta factura contiene la informacion de los productos adquiridos, las cantidades, el precio total pagado y los datos del comprador. El usuario puede descargarla directamente desde el proceso de pagos.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/OrderController.php`  
- **Linea exacta:** Arranca en la linea **85**, en el metodo `downloadInvoice(string $id)`, encargado de invocar la libreria `Barryvdh\DomPDF` para compilar y transmitir el archivo.

<img width="632" height="564" alt="image" src="https://github.com/user-attachments/assets/faf02100-fbc4-4c2c-a9bb-4a97d6639f3f" />

## 5. Sistema de Reseñas y Calificaciones de Productos

El sistema incorpora una funcionalidad de **reseñas y calificaciones** que permite a los usuarios registrados compartir su experiencia con los productos disponibles en el catalogo. Los usuarios pueden asignar una puntuacion de **1 a 5 estrellas** y escribir un comentario relacionado con el producto.

Las reseñas publicadas se muestran directamente en la pagina de detalle del producto, permitiendo que otros usuarios conozcan las experiencias y opiniones de compradores anteriores. Cada reseña presenta la calificacion otorgada mediante estrellas, el comentario realizado, el usuario que la publico y la fecha de registro.

Ademas, la pagina cuenta con un formulario denominado **"Deja tu Reseña"**, mediante el cual el usuario puede seleccionar una calificacion entre 1 y 5 y escribir un comentario antes de publicarlo.

Una vez que la reseña es enviada correctamente, el sistema muestra un mensaje de confirmacion indicando que la **reseña fue registrada correctamente**, proporcionando una respuesta visual al usuario sobre el resultado de la operacion.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/ReviewController.php`  
- **Metodo principal:** `store()`, encargado de validar y registrar la reseña asociada al producto y al usuario autenticado.
- **Vista:** `resources/views/product/show.blade.php`, donde se muestran las reseñas existentes y el formulario para agregar una nueva.
- **Modelo:** `app/Models/Review.php`, encargado de representar y gestionar la informacion de cada reseña.
- **Rutas:** `routes/web.php`, donde se define la ruta utilizada para almacenar las reseñas.

La funcionalidad permite validar que la calificacion se encuentre dentro del rango establecido de **1 a 5** y que el comentario cumpla con las condiciones requeridas antes de almacenar la informacion en la base de datos.

<img width="1080" height="1185" alt="WhatsApp Image 2026-09-14 at 12 07 18 PM" src="https://github.com/user-attachments/assets/ffff35f3-a077-4e0c-accf-4359bf0e180e" />


