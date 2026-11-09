# FFF

##   **Diagrama de Arquitectura MVC**

Este diagrama desglosa el viaje completo de los datos desde que el usuario de UrbanVibe Wear hace un clic hasta que ve el resultado, e incluye explícitamente la comunicación con **aplicaciones externas** y con **servicios de terceros**, tal como exige la segunda entrega. Todo el sistema se despliega dentro de un **servidor en GCP** mediante **Docker**, y los textos visibles se resuelven siempre con **LANG** (archivos de idioma), sin cadenas "quemadas" en controladores ni vistas.

**0. Leyenda y Entorno (GCP Server)**

Todo el sistema vive dentro de un **GCP Server** y, en su interior, la aplicación se agrupa en la **Laravel Suite**. La leyenda del diagrama define cuatro tipos de conexión usados entre los bloques: **Dependency** (una capa depende de otra), **Communication** (comunicación directa), **«Eloquent / Relations»** (relaciones entre modelos gestionadas por el ORM) y **Request / Response** (intercambio petición–respuesta). Toda la suite se despliega con **Docker**, y los textos visibles se resuelven siempre con **LANG** (archivos de idioma), sin cadenas "quemadas" en controladores ni vistas.

**1. Actores externos (quién entra y quién nos consume)**

* **Client (Web browser)**: el usuario final envía la Petición HTTP (Request) y recibe la Respuesta. Antes de llegar a la aplicación pasa por el **Admin & Auth Middleware (gate, admin)**, que valida sesión y rol, y luego por routes/web.php.

* **External App (Equipo 4)**: aplicación externa que **consume el servicio web** de UrbanVibe Wear. Su comunicación es Request / Response en formato **JSON** y entra por routes/api.php (no por las rutas web). Esto cubre el requisito de que una aplicación externa se comunique con los servicios implementados.

**2. Relación Cliente-Servidor (Rutas)**

* **Rutas (routes/web.php y routes/api.php)**: Reciben la URL (la Petición HTTP) y tienen la responsabilidad única de conectarla con el método del controlador correspondiente. Está estrictamente prohibido que las rutas contengan lógica de negocio, validaciones o retornos directos a vistas. Se referencian usando la sintaxis de clase (String-based reference, ej. [ProductController::class, 'index']).

**3. Capa Controlador**

* **El Puente**: El controlador es el puente entre lo que pide el usuario y los datos del sistema. Los métodos deben tener tipados estrictos en sus parámetros.

* **Cero validaciones internas**: El Controlador delega toda la responsabilidad de validar datos a un archivo externo llamado FormRequests para mantener el código que respire, limpio y evitar duplicidad.

* **Comunicación con la Vista**: Una vez que el Controlador obtiene los datos del Modelo, los empaqueta y se los envía a la Vista utilizando obligatoriamente la variable estructurada $viewData como arreglo asociativo.

* **Grupos de controladores (según el diagrama)**: **Admin / Controller** (gestión de Product, Categories, Users), **User / Controller** (Wishlist, Home, Profile, Catalog, Cart, Order, Reviews, Products), **Authentication / Controller** (login, register, session) y **API & Integration Controllers** (ProductApiController, PartnerProductController, WeatherController) que publican y consumen las integraciones externas.

**4. Capa Vista (Views)**

* **Principio DRY**: Ninguna vista repite estructura HTML; todas centralizan su diseño extendiendo de un Layout maestro.

* **Bloques de vistas (según el diagrama)**: **Admin Dashboard** (products, categories, users, orders, reviews), **User** (welcome, home, profile, catalog, order, wishlist, payment, cart), **Authentication** (login, registration, reset password, new password), **Layouts** (estructura común del sitio) y **Components** (header, nav, product cards).

* **Renderizado**: una vez que la Vista procesa el arreglo asociativo $viewData que le entregó el Controlador, el servidor envía la Respuesta HTTP de vuelta al Cliente a través del enrutador para que la página de UrbanVibe Wear se cargue en pantalla. Todos los textos de las vistas se obtienen con LANG.

**5. Capa Modelo (El Dominio y los Datos)**

* **Convenciones estrictas**: Es la representación del diagrama de clases. Los modelos se ubican en app/Models y se nombran en singular usando PascalCase (ej. Product), y las variables deben llamarse igual que el modelo.

* **Relaciones Eloquent (según el diagrama)**: el bloque Models muestra las relaciones belongsTo entre las entidades: Payment belongsTo Order, Order belongsTo User, Product belongsTo Category, y Review belongsTo Product y User.

* **Encapsulamiento total**: La interacción con los atributos privados se hace únicamente a través de funciones accesoras (getters y setters). Si el modelo tiene la característica HasFactory, obligatoriamente debe tener un Factory relacionado.

* **Base de datos y ORM**: Para comunicarse con la base de datos MySQL, el Modelo utiliza obligatoriamente Eloquent ORM. El uso de sentencias SQL crudas está prohibido, asegurando una carga dinámica óptima.

* **Nomenclatura de BD**: Al mapear la base de datos, el ORM espera de forma predeterminada que las tablas estén en plural y sus columnas escritas en formato snake_case (ej. create_products_table).

**6. Servicios externos consumidos (External APIs Consumed)**

El diagrama muestra un bloque donde la aplicación **consume servicios de otros**, mediante HTTP GET / Petición REST. Esto cubre el requisito de que la aplicación se comunique con otros servicios utilizados.

* **Equipo precedente (Equipo 2 - 34.60.117.225)**: a través de PartnerProductController + PartnerApiService se consulta la API del equipo anterior (http://34.60.117.225/api/products). El servicio normaliza la respuesta y, si la API no responde, usa un catálogo de respaldo (fallback). El resultado se muestra en una vista propia de productos aliados.

* **Open-Meteo Weather (compañía tercera)**: a través de WeatherController + WeatherService se consume la API pública de Open-Meteo para obtener el clima actual (Medellín por defecto) y generar una recomendación de outfit que se despliega en la cabecera. Ante un fallo de red, entrega datos de respaldo.

**7. Servicio web propio (lo que UrbanVibe Wear expone)**

* **ProductApiController**: expone la información del catálogo en formato JSON mediante index(request) : JsonResponse y show(id) : JsonResponse. Publica la **lista de productos en venta** (nombre, precio final, stock, categoría, imagen) incluyendo el **enlace directo (url)** a la vista de cada producto. Las rutas son /api/v1/products y /api/v1/products/{id}, y es el servicio que consume la External App (Equipo 4).

**8. Inversión de Dependencias (DIP)**

* El diagrama incluye el bloque **Inversion of Dependencies (DIP)** con dos casos: exportación de facturas (Invoice PDF / CSV) y pasarelas de pago (Payment Gateways). La capa de servicios depende de las interfaces InvoiceExporterInterface y PaymentGatewayInterface; las implementaciones concretas (PdfInvoiceExporter / CsvInvoiceExporter y CreditCardPaymentGateway / PaypalPaymentGateway) se seleccionan en tiempo de ejecución mediante fábricas (InvoiceExporterFactory y PaymentGatewayFactory), sin acoplar el controlador a una clase concreta.

**9. Sistemas de apoyo, Persistencia y Despliegue**

* **Mailing system**: envío de correos (confirmaciones, recuperación de contraseña) disparado desde los controladores.

* **Eloquent CRM + MySQL Database**: Eloquent actúa como capa ORM que conecta los modelos con la base de datos MySQL, almacenamiento persistente del dominio.

* **Migrations**: el esquema de la base de datos se crea y evoluciona con migraciones (tablas en plural, columnas en snake_case; ej. create_products_table, update_role_thing_table).

* **Docker en GCP**: toda la Laravel Suite (rutas, controladores, servicios, modelos y vistas) se empaqueta y despliega en contenedores sobre el GCP Server.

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

* **Product**: Representa la mercancía a vender.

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

* **Atributos**: - rating : string (la calificación) y - comment : string.

* **Método**: addReview().

**Wishlist**: Permite a los clientes guardar productos de interés para facilitar su compra en el futuro. Une al usuario con un producto específico.

* **Relaciones**: Un User y un Product pueden tener de 0 a muchas (0..*) entradas de lista de deseos.

* **Atributos**: - createdAt : date (fecha en la que se guardó el deseo).

* **Método**: checkout() (para enviar los productos directamente a un pedido).

**5. Inversión de Dependencias (Interfaces y Servicios)**

Para cumplir el principio de inversión de dependencias (DIP), el dominio no depende de implementaciones concretas sino de **abstracciones (interfaces)**. En el diagrama estas interfaces se dibujan con el estereotipo «interface» y sus clases concretas se conectan con la relación "implements".

* **InvoiceExporterInterface**: abstracción para exportar la factura de un pedido. Expone + export(order) : Response y + getFormat() : string. La implementan dos clases concretas: **PdfInvoiceExporter** (factura en PDF) y **CsvInvoiceExporter** (factura en CSV). El método generateInvoice() de Order depende de esta interfaz, no de una clase concreta.

* **PaymentGatewayInterface**: abstracción para procesar el cobro de un pedido. Expone + process(order, paymentData) : Payment y + getGatewayName() : string. La implementan dos clases concretas: **CreditCardPaymentGateway** (pago con tarjeta) y **PaypalPaymentGateway** (pago con PayPal). La clase Payment "uses (DIP)" esta interfaz, de modo que se puede añadir una nueva pasarela sin modificar el dominio.

**6. Controladores y Servicios de Integración**

En la parte superior del diagrama se incluyen los controladores y servicios que conectan el dominio con el exterior. Se relacionan con el dominio mediante dependencias de uso: un controlador "injects" (inyecta) su servicio, y los servicios "fetches external" (obtienen datos externos), "recommends outfits" (recomiendan sobre Product) o "exposes JSON" (exponen el dominio como JSON).

* **PartnerProductController**: controlador que muestra los productos del equipo aliado. Atributo - partnerService : PartnerApiService; métodos + index() : View y + show(ad : string) : View. Inyecta (injects) el servicio del aliado para delegarle la consulta.

* **PartnerApiService**: servicio que consume la API del equipo precedente. Atributo - apiUrl : string; métodos + getProducts() : array y + getProduct(ad : string) : array. Obtiene datos externos (fetches external) que se mapean sobre la estructura de Product.

* **WeatherController**: controlador que muestra el clima y la recomendación de ropa. Atributo - weatherService : WeatherService; método + index(request) : View. Inyecta (injects) el servicio de clima.

* **WeatherService**: servicio que consume la API de clima de terceros. Atributo - cities : array; métodos + getCurrentWeather() : array y + getWeatherRecommendation() : array. Consulta recomendaciones (queries recommendations) y recomienda outfits (recommends outfits) a partir de las categorías de Product.

* **ProductApiController**: controlador que expone la información del catálogo como servicio web. Métodos + index(request) : JsonResponse y + show(id) : JsonResponse. Expone Product en formato JSON (exposes JSON) para que las aplicaciones externas lo consuman.


<img width="598" height="1024" alt="image" src="https://github.com/user-attachments/assets/2b0d8d90-68d9-4111-a0a9-4ca27e184aa4" />

