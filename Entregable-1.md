## 1. **Logo Equipo** 

<img width="750" height="790" alt="image" src="https://github.com/user-attachments/assets/a66d9393-d6de-4524-8082-f8e9c42f476f" />

## 2. **Modelo Verbal Definitivo** 

### Descripción del Proyecto 

UrbanVibe Wear es una plataforma de comercio electronico especializada en la venta de prendas de estilo urbano, dirigida a un público general sin distinción de talla. La plataforma permitirá a los usuarios explorar un catálogo organizado por categorías, consultar las características de cada producto, como talla y disponibilidad, gestionar un carrito de compras, realizar pedidos y gestionar el proceso de pago.  Adicionalmente, los usuarios podrán compartir su experiencia mediante reseñas y valoraciones sobre los productos adquiridos. El sistema busca ofrecer una experiencia de compra intuitiva y accesible, facilitando la búsqueda, selección y adquisición de prendas de forma sencilla y organizada. 

### Alcance del proyecto 

El proyecto cubrirá el flujo completo del negocio: desde el registro y autenticación de usuarios, pasando por la navegación y compra de productos, hasta la generación de la orden, el procesamiento del pago y la posibilidad de calificar los productos comprados. La aplicación contará con dos secciones diferenciadas: una para el usuario final (catálogo, compras, reseñas) y otra administrativa (CRUD de productos, categorías y gestión de pedidos). Quedan fuera del alcance funcionalidades como pasarelas de pago reales, la gestión física de inventarios, logística de envíos o integración con proveedores externos, ya que el proyecto se enfoca en modelar el dominio de negocio y su arquitectura de software. La solución se desarrollará como aplicación web con Laravel 13 y base de datos MySQL. 

### Actores involucrados 

* **Usuario/Cliente**: Persona que utiliza la plataforma para la consulta los productos, realiza pedidos, efectúa pagos y puede publicar reseñas y valoraciones sobre los productos. 

* **Administrador**: Usuario encargado de gestionar la información de productos, categorías y pedidos dentro de la plataforma. 

* **Sistema/Plataforma**: Responsable de procesar las transacciones, calcular subtotales y totales, actualizar el stock disponible y generar las facturas correspondientes. 

### Beneficios de la propuesta 

UrbanVibe Wear permitirá centralizar el proceso de venta de ropa de estilo urbano en una plataforma web, facilitando a los clientes la búsqueda y selección de productos sin necesidad de desplazarse físicamente a una tienda.  Para el negocio, se centraliza la gestión de inventario, ventas y retroalimentación de clientes en un solo sistema. Finalmente, la separación entre la sección de usuario y la sección administrativa permitirá mantener una gestión organizada de la tienda. 

## 3. **Diagrama de clases**

Este diagrama de clases representa el núcleo del dominio de la aplicación de e-commerce UrbanVibe Wear, enfocándose exclusivamente en la lógica de negocio y los modelos de datos, dejando de lado los controladores o la infraestructura.  

**Clases/Modelos**: Escritas en singular y utilizando la notación PascalCase. Las instancias de estas clases deben llamarse igual que el modelo.  

**Atributos**: Son estrictamente privados (-), en camelCase, y declaran su tipo mediante la notación atributo : tipo. Está prohibido repetir el nombre de la clase en el atributo y no llevan punto y coma (;) al final.  

**Métodos Base**: Toda clase finaliza obligatoriamente con los métodos + getters(), + setters() y + CRUD(). La visibilidad acordada para los métodos en este diseño conceptual es pública (+) y escrita en camelCase.  

**Encapsulamiento Obligatorio**: Todos los atributos del modelo deben accederse de forma estricta mediante funciones accesoras (los getters y setters). Esto aplica también para las relaciones de Eloquent.  

**Relaciones**: No se utilizan flechas de dependencia, agregación o composición. Se emplean únicamente líneas simples con cardinalidades numéricas como 1, 0.., o 1... Arreglos: El uso de la notación List (ej. List, representado en Mermaid como ListProduct) en los tipos de datos indica un arreglo o colección de múltiples instancias relacionadas.  

Explicación del Dominio de Negocio 

**1. Gestión de Usuarios**  

**User**: Es la entidad central que interactúa con el sistema. Contiene información personal básica.  

* **Atributos clave**: - email : string, - password : string, y - role : string. Posee colecciones para sus pedidos (orders), reseñas (reviews) y listas de deseos (wishlists).  

* **Métodos**: Requiere un método + authenticate(). Nota de BD: Al pasar a base de datos, esta tabla deberá llamarse users (en plural).  

**2. Catálogo de Productos** 

**Category**: Agrupa los productos para facilitar la navegación.  

Tiene una relación de 1 a muchos (0..) con Product. Una categoría puede tener de cero a múltiples productos, representados en su atributo - products : List.  

* **Product**: Representa la mercancía a vender.  

* **Atributos clave**: Detalles como - size : string, - color : string, - stock : int, y su relación inversa - category : Category. También contiene colecciones para orderItems, reviews y wishlists.  

* **Métodos**: Incluye lógica de negocio como checkAvailability() y updateStock().  

**3. Proceso de Venta (Pedidos)** 

**Order**: Representa una orden de compra realizada por el usuario.  

* **Relaciones**: Un User puede tener de 0 a muchos (0..) pedidos, pero cada Order pertenece a un único (1) User.  

* **Métodos**: generateInvoice() y changeStatus() (que requerirá recibir el nuevo estado como parámetro).  

**OrderItem**: Rompe la relación de muchos a muchos entre el pedido y el producto, detallando qué se compró en cada línea de la orden.  

* **Atributos**: - quantity : int, - unitPrice : float, y - subtotal : float. Cada ítem referencia a un único (1) Product y a un único (1) Order.  

* **Método**: calculateSubtotal(), que internamente multiplicará la cantidad por el precio unitario.  

**Payment**: Registra la transacción financiera del pedido.  

* **Relación**: Un Order tiene exactamente un (1) Payment.  

* **Métodos**: processTransaction() y verifyTransaction() (requerirán parámetros como el método de pago y el monto total).  

**4. Interacción del Cliente**  

**Review**: Permite la retroalimentación. Une al usuario con un producto específico.  

* **Relaciones**: Un User y un Product pueden tener de 0 a muchas (0..) reseñas.  

* **Atributos**: rating : int (la calificación) y comment : string.  

* **Método**: addReview().  

**Wishlist**: Permite a los clientes guardar productos de interés para facilitar su compra en el futuro. Une al usuario con un producto específico.  

* **Relaciones**: Un User y un Product pueden tener de 0 a muchas (0..) entradas de lista de deseos.  

* **Atributos**: createdAt : date (fecha en la que se guardó el deseo).  

* **Método**: checkout() (para enviar los productos directamente a un pedido). 

<img width="598" height="1024" alt="diagrama de clases" src="https://github.com/user-attachments/assets/eee2a024-46e2-40fa-9786-e3b457d95948" />

## 4. **Diagrama de Arquitectura MVC** 
Este diagrama desglosa el viaje completo de los datos desde que el usuario de UrbanVibe Wear hace un clic hasta que ve el resultado:

**1. Relación Cliente-Servidor**
* **Rutas (routes/web.php)**: Reciben la URL (la Petición HTTP) y tienen la responsabilidad única de conectarla con el método del controlador correspondiente. Está estrictamente prohibido que las rutas contengan lógica de negocio, validaciones o retornos directos a vistas. Se referencian usando la sintaxis de clase (String-based reference, ej. [ProductController::class, 'index']).

**2. Capa Controlador**
* **El Puente**: El controlador es el puente entre lo que pide el usuario y los datos del sistema. Los métodos deben tener tipados estrictos en sus parámetros.
* **Cero validaciones internas**: El Controlador delega toda la responsabilidad de validar datos a un archivo externo llamado FormRequests para mantener el código que respire, limpio y evitar duplicidad.
* **Comunicación con la Vista**: Una vez que el Controlador obtiene los datos del Modelo, los empaqueta y se los envía a la Vista utilizando obligatoriamente la variable estructurada $viewData como arreglo asociativo.

**3. Capa Modelo (El Dominio y los Datos)**
* **Convenciones estrictas**: Es la representación de tu diagrama de clases. Los modelos se ubican en app/Http/Models y se nombran en singular usando PascalCase (ej. Product), y las variables deben llamarse igual que el modelo.
* **Encapsulamiento total**: La interacción con los atributos privados se hace únicamente a través de funciones accesoras (getters y setters). Si el modelo tiene la característica HasFactory, obligatoriamente debe tener un Factory relacionado.
* **Base de datos y ORM**: Para comunicarse con la base de datos MySQL, el Modelo utiliza obligatoriamente Eloquent ORM. El uso de sentencias SQL crudas está prohibido, asegurando una carga dinámica óptima.
* **Nomenclatura de BD**: Al mapear la base de datos, el ORM espera de forma predeterminada que las tablas estén en plural y sus columnas escritas en formato snake_case (ej. create_products_table).

**4. Capa Vista**
* **Principio DRY (Don't Repeat Yourself)**: Ninguna vista repite estructura HTML; todas centralizan su diseño extendiendo de un Layout maestro (layout.blade.php).
* **Renderizado**: Una vez que la Vista procesa el arreglo asociativo $viewData que le entregó el Controlador, el Servidor envía la Respuesta HTTP (con el HTML, CSS y JS compilado) de vuelta al Cliente, pasando a través del enrutador para que la página de UrbanVibe Wear se cargue en su pantalla.

<img width="2000" height="600" alt="image" src="https://github.com/user-attachments/assets/7463f5ba-0d34-4989-b742-5feb2a96a241" />

## Pantallazos importantes

### Gestión del Producto (Admin)

<img width="1400" height="800" alt="image" src="https://github.com/user-attachments/assets/4c3cf6a6-61a6-43c0-b75f-8df6e8af489d" />

Interfaz exclusiva para administradores que permite editar de forma detallada los atributos de un producto existente. Desde este panel, el administrador puede actualizar datos fundamentales del catálogo como el nombre, categoría, descripción completa, precios, descuentos aplicables, cantidad en inventario (stock) y la imagen representativa del producto, garantizando así un control total sobre los artículos ofrecidos en la tienda.

### Registrar pagos (Usuario)

<img width="1458" height="763" alt="Captura de pantalla 2026-09-13 a la(s) 11 40 41 p m" src="https://github.com/user-attachments/assets/3c052cc6-1944-4fe6-a75e-c1616251ce09" />

Interfaz transaccional donde el usuario final procede a registrar los datos de pago para finalizar su compra. Desde esta sección se gestiona el monto correspondiente a la orden, la selección del método de pago y la introducción de la referencia de transacción necesaria para confirmar y validar el estado financiero del pedido.


### Generación de Reseñas y Calificaciones de Productos (Usuario)

<img width="1080" height="1185" alt="WhatsApp Image 2026-09-14 at 12 07 18 PM" src="https://github.com/user-attachments/assets/ffff35f3-a077-4e0c-accf-4359bf0e180e" />

Interfaz destinada a la interacción de los usuarios con los productos mediante un sistema de reseñas y calificaciones. Desde esta sección, los usuarios pueden seleccionar una puntuación de **1 a 5 estrellas** y agregar un comentario relacionado con su experiencia con el producto.

Las reseñas registradas se muestran en la página de detalle del producto, permitiendo consultar la valoración otorgada, el comentario realizado, el usuario que publicó la reseña y la fecha de registro. De esta manera, otros usuarios pueden conocer las opiniones y experiencias relacionadas con los productos disponibles en el catálogo.

El formulario **"Deja tu Reseña"** permite ingresar la calificación y el comentario correspondiente para posteriormente publicar la opinión. Una vez completado el proceso correctamente, el sistema muestra un mensaje de confirmación indicando que la **reseña fue registrada correctamente**.

La funcionalidad también incorpora validaciones para garantizar que la calificación se encuentre dentro del rango permitido de **1 a 5 estrellas** y que la información ingresada cumpla con los requisitos establecidos antes de ser almacenada en la base de datos.

