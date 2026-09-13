# Funcionalidades Principales de Urbanvibe-wear

A continuacion se describen 4 funcionalidades destacadas e interesantes que han sido implementadas en el proyecto:

## 1. Sistema de Lista de Deseos (Wishlist)
Los usuarios registrados pueden interactuar con los productos de manera personalizada mediante la lista de deseos. Esta funcionalidad permite guardar productos que resultan de interes para una posible compra futura. El usuario puede visualizar su lista, revisar detalles de los productos guardados, eliminarlos si cambia de opinion, o trasladar todos los articulos directamente al proceso de compra (checkout) de forma rapida y sencilla con un solo clic.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/WishlistController.php`  
- **Linea exacta:** Arranca en la linea **15** (definicion de la clase) con metodos clave como `store()` (linea 30) y `checkout()` (linea 59).

<img width="1800" height="800" alt="image" src="https://github.com/user-attachments/assets/8cd8aa84-b498-43e4-bfc3-0de30d690017" />


## 2. Ordenamiento Avanzado y Filtros
El catalogo de productos cuenta con un sistema de busqueda y filtrado avanzado para mejorar la experiencia del usuario. Los clientes pueden filtrar los articulos por categoria especifica, seleccionar el rango de precios deseado y filtrar por caracteristicas particulares como talla y color. Ademas, el sistema permite ordenar dinamicamente los resultados encontrados segun relevancia o precio, lo que facilita encontrar la prenda perfecta rapidamente.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/ProductController.php`  
- **Linea exacta:** Arranca en la linea **18**, especificamente dentro del metodo `index(Request $request)` donde se procesan los parametros GET de filtrado y ordenamiento.

<img width="242" height="660" alt="image" src="https://github.com/user-attachments/assets/36e559bd-87f3-40d9-8233-660bd3581844" />

## 3. Alerta de Stock Bajo
El sistema cuenta con un mecanismo visual preventivo para informar a los usuarios sobre la disponibilidad del inventario en tiempo real. En la vista de detalles de cada producto, se evalua la cantidad de unidades disponibles (stock); si el producto esta agotado, el boton de compra se deshabilita automaticamente y se muestra una alerta visual en color rojo, evitando compras de articulos sin inventario y mejorando la confiabilidad de la tienda.

**Implementacion:**  
- **Archivo:** `resources/views/product/show.blade.php`  
- **Linea exacta:** Arranca en la linea **37** (validacion de la etiqueta de stock) y continua en la linea **54** con la validacion condicional de Blade (`@if ($viewData['product']->getStock() > 0)`) para deshabilitar el boton de compra.

<img width="228" height="286" alt="image" src="https://github.com/user-attachments/assets/de458b69-7c2b-41c6-b003-66b1655deef6" />


## 4. Generacion y Descarga de Facturas en PDF
Una vez que un usuario completa exitosamente un pedido, el sistema genera de forma dinamica una factura detallada en formato PDF. Esta factura contiene la informacion de los productos adquiridos, las cantidades, el precio total pagado y los datos del comprador. El usuario puede descargarla directamente desde el historial de pedidos, brindando una experiencia profesional y un comprobante valido de su compra.

**Implementacion:**  
- **Archivo:** `app/Http/Controllers/OrderController.php`  
- **Linea exacta:** Arranca en la linea **85**, en el metodo `downloadInvoice(string $id)`, encargado de invocar la libreria `Barryvdh\DomPDF` para compilar y transmitir el archivo.

<img width="632" height="564" alt="image" src="https://github.com/user-attachments/assets/faf02100-fbc4-4c2c-a9bb-4a97d6639f3f" />
