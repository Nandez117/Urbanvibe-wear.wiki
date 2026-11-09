# FFF

<img width="1024" height="572" alt="image" src="https://github.com/user-attachments/assets/c1cb7e59-3121-465f-a279-3810ad5bd07c" />

##  **Diagrama de clases**

Este diagrama de clases representa el núcleo del dominio de la aplicación de e-commerce UrbanVibe Wear, enfocándose exclusivamente en la lógica de negocio y los modelos de datos, dejando de lado los controladores o la infraestructura.

**Clases/Modelos**: Escritas en singular y utilizando la notación PascalCase. Las instancias de estas clases deben llamarse igual que el modelo.

**Atributos**: Son estrictamente privados (-), en camelCase, y declaran su tipo mediante la notación atributo : tipo. Está prohibido repetir el nombre de la clase en el atributo y no llevan punto y coma (;) al final.

**Métodos Base**: Toda clase finaliza obligatoriamente con los métodos + getters(), + setters() y + CRUD(). La visibilidad acordada para los métodos en este diseño conceptual es pública (+) y escrita en camelCase.

**Encapsulamiento Obligatorio**: Todos los atributos del modelo deben accederse de forma estricta mediante funciones accesoras (los getters y setters). Esto aplica también para las relaciones de Eloquent.

**Relaciones**: No se utilizan flechas de dependencia, agregación o composición. Se emplean únicamente líneas simples con cardinalidades numéricas como 1, 0..*, o 1..*. Arreglos: El uso de la notación List (ej. List<Product>, representado en Mermaid como ListProduct) en los tipos de datos indica un arreglo o colección de múltiples instancias relacionadas.

Explicación del Dominio de Negocio

**1. Gestión de Usuarios**

**User**: Es la entidad central que interactúa con el sistema. Contiene información personal básica.

* **Atributos clave**: - email : string, - password : string, - phone : string y - role : string. Posee la colección de pedidos (orders) y la relación de lista de deseos (wishlists), además de sus reseñas (reviews).

* **Métodos**: Requiere un método + authenticate(). Nota de BD: Al pasar a base de datos, esta tabla deberá llamarse users (en plural).

**2. Catálogo de Productos**

**Category**: Agrupa los productos para facilitar la navegación.

Tiene una relación de 1 a muchos (0..*) con Product. Una categoría puede tener de cero a múltiples productos, representados en su atributo - products : List<Product>.

* **Product**: Representa la mercancía a vender. Es, además, la entidad que se expone a través del servicio web JSON para los equipos externos.

* **Atributos clave**: Detalles como - price : float, - color : string, - material : string, - stock : int, - image : string, y su relación inversa - category : Category. También contiene colecciones para orderItems y reviews.

* **Métodos**: Incluye lógica de negocio como checkAvailability() y updateStock().

**3. Proceso de Venta (Pedidos)**

**Order**: Representa una orden de compra realizada por el usuario.

* **Atributos clave**: - orderNumber : string, - creationDate : date y - totalAmount : float.

* **Relaciones**: Un User puede tener de 0 a muchos (0..*) pedidos, pero cada Order pertenece a un único (1) User.

* **Métodos**: generateInvoice() y changeStatus() (que requerirá recibir el nuevo estado como parámetro).

**OrderItem**: Rompe la relación de muchos a muchos entre el pedido y el producto, detallando qué se compró en cada línea de la orden.

* **Atributos**: - quantity : int, - unitPrice : float, y - subtotal : float. Cada ítem referencia a un único (1) Product y a un único (1) Order.

* **Método**: calculateSubtotal(), que internamente multiplicará la cantidad por el precio unitario.

**Payment**: Registra la transacción financiera del pedido.

* **Atributos**: - amount : string y su relación inversa - order : Order.

* **Relación**: Un Order tiene exactamente un (1) Payment.

* **Métodos**: processTransaction() y verifyTransaction() (requerirán parámetros como el método de pago y el monto total).

**4. Interacción del Cliente**

**Review**: Permite la retroalimentación. Une al usuario con un producto específico.

* **Relaciones**: Un User y un Product pueden tener de 0 a muchas (0..*) reseñas.

* **Atributos**: - rating : int (la calificación) y - comment : string.

* **Método**: addReview().

**Wishlist**: Permite a los clientes guardar productos de interés para facilitar su compra en el futuro. Une al usuario con un producto específico.

* **Relaciones**: Un User y un Product pueden tener de 0 a muchas (0..*) entradas de lista de deseos.

* **Atributos**: - createdAt : date (fecha en la que se guardó el deseo).

* **Método**: checkout() (para enviar los productos directamente a un pedido).

**5. Inversión de Dependencias (Interfaces y Servicios)**

Para cumplir el principio de inversión de dependencias (DIP), el dominio no depende de implementaciones concretas sino de **abstracciones (interfaces)**. En el diagrama estas interfaces se dibujan con el estereotipo «interface» y sus clases concretas se conectan con la relación "implements".

* **InvoiceExporterInterface**: abstracción para exportar la factura de un pedido. Expone + export(order) : Response y + getFormat() : string. La implementan dos clases concretas: **PdfInvoiceExporter** (factura en PDF) y **CsvInvoiceExporter** (factura en CSV). El método generateInvoice() de Order depende de esta interfaz, no de una clase concreta.

* **PaymentGatewayInterface**: abstracción para procesar el cobro de un pedido. Expone + process(order, paymentData) : Payment y + getGatewayName() : string. La implementan dos clases concretas: **CreditCardPaymentGateway** (pago con tarjeta) y **PaypalPaymentGateway** (pago con PayPal). La clase Payment "uses (DIP)" esta interfaz, de modo que se puede añadir una nueva pasarela sin modificar el dominio.

<img width="598" height="1024" alt="image" src="https://github.com/user-attachments/assets/2b0d8d90-68d9-4111-a0a9-4ca27e184aa4" />

