## 1. **Logo Equipo** 

<img width="750" height="790" alt="image" src="https://github.com/user-attachments/assets/a66d9393-d6de-4524-8082-f8e9c42f476f" />


## 2. **Modelo Verbal Definitivo** 

### Descripción del Proyecto 

UrbanVibe Wear es una tienda virtual especializada en la venta de prendas de estilo urbano (t-shirts y hoodies), dirigida a un público general sin distinción de talla. La plataforma permitirá a los usuarios explorar un catálogo organizado por categorías, consultar las características de cada producto, como talla, color, material y disponibilidad, gestionar un carrito de compras, realizar pedidos y gestionar el proceso de pago.  

Adicionalmente, los usuarios podrán compartir su experiencia mediante reseñas y valoraciones sobre los productos adquiridos. El sistema busca ofrecer una experiencia de compra intuitiva y accesible, facilitando la búsqueda, selección y adquisición de prendas de forma sencilla y organizada. 

### Alcance del proyecto 

El proyecto cubrirá el flujo completo del negocio: desde el registro y autenticación de usuarios, pasando por la navegación y compra de productos, hasta la generación de la orden, el procesamiento del pago y la posibilidad de calificar los productos comprados. La aplicación contará con dos secciones diferenciadas: una para el usuario final (catálogo, compras, reseñas) y otra administrativa (CRUD de productos, categorías y gestión de pedidos). 

Quedan fuera del alcance funcionalidades como pasarelas de pago reales, la gestión física de inventarios, logística de envíos o integración con proveedores externos, ya que el proyecto se enfoca en modelar el dominio de negocio y su arquitectura de software. La solución se desarrollará como aplicación web con Laravel 13 y base de datos MySQL. 

### Actores involucrados 

* Usuario/Cliente: Persona que utiliza la plataforma para la consulta los productos, realiza pedidos, efectúa pagos y puede publicar reseñas y valoraciones sobre los productos. 

* Administrador: Usuario encargado de gestionar la información de productos, categorías y pedidos dentro de la plataforma. 

* Sistema/Plataforma: Responsable de procesar las transacciones, calcular subtotales y totales, actualizar el stock disponible y generar las facturas correspondientes. 

### Beneficios de la propuesta 

UrbanVibe Wear permitirá centralizar el proceso de venta de camisetas y buzos en una plataforma web, facilitando a los clientes la búsqueda y selección de productos sin necesidad de desplazarse físicamente a una tienda.  

Para el negocio, centraliza la gestión de inventario, ventas y retroalimentación de clientes en un solo sistema, permitiendo tomar decisiones informadas (por ejemplo, identificar los productos más vendidos o mejor calificados) y escalar la operación de forma ordenada gracias a una arquitectura MVC bien estructurada sobre Laravel. 

Finalmente, la separación entre la sección de usuario y la sección administrativa permitirá mantener una gestión organizada de la tienda, facilitando al administrador el mantenimiento de la información del sistema y ofreciendo al cliente una interfaz enfocada en la consulta y compra de productos. 

## 3. **Diagrama de clases**
 Este diagrama de clases representa el núcleo del dominio de la aplicación de e-commerce UrbanVibe Wear, enfocándose exclusivamente en la lógica de negocio y los modelos de datos, dejando de lado los controladores o la infraestructura. 

* Clases/Modelos: Escritas en singular y utilizando la notación PascalCase. Las instancias de estas clases deben llamarse igual que el modelo.  

* Atributos: Son estrictamente privados (-), en camelCase, y declaran su tipo mediante la notación atributo:tipo. Está prohibido repetir el nombre de la clase en el atributo y no llevan punto y coma (;) al final. 

* Métodos Base: Toda clase finaliza obligatoriamente con los métodos - getters(), - setters() y - CRUD(). La visibilidad acordada para los métodos en este diseño conceptual es privada (-) y escrita en camelCase. 

* Encapsulamiento Obligatorio: Todos los atributos del modelo deben accederse de forma estricta mediante funciones accesoras (los getters y setters). Esto aplica también para las relaciones de Eloquent.  

* Relaciones: No se utilizan flechas de dependencia, agregación o composición. Se emplean únicamente líneas simples con cardinalidades numéricas como 1, 0..*, o 1..*. 

* Arreglos: El uso de corchetes [] en los tipos de datos (ej. Product[]) indica un arreglo de múltiples instancias relacionadas. 

Explicación del Dominio de Negocio (Clase por Clase) 

### 1. Gestión de Usuarios 

* User: Es la entidad central que interactúa con el sistema. Contiene información personal básica. 

* Atributos clave: - email:string, - password:string, y - role:string. Posee arreglos para sus pedidos. 

* Métodos: Requiere un método - authenticate(). 

_Nota de BD: Al pasar a base de datos, esta tabla deberá llamarse users (en plural)._  

### 2. Catálogo de Productos 

* Category: Agrupa los productos para facilitar la navegación. 

* * Tiene una relación de 1 a muchos (0..*) con Product. Una categoría puede tener de cero a múltiples productos, representados en su atributo - products:Product[]. 

* Product: Representa la mercancía a vender (las camisas y buzos urbanos). 

* * Atributos clave: Detalles como - size:string, - color:string, - stock:int, y su relación inversa - category:Category. 

* * Métodos: Incluye lógica de negocio como - checkAvailability() y - updateStock(). 

### 3. Proceso de Venta (Pedidos) 

* Order: Representa una orden de compra realizada por el usuario. 

* * Relaciones: Un User puede tener de 0 a muchos (0..*) pedidos, pero cada Order pertenece a un único (1) User. 

* * Métodos: - generateInvoice() y - changeStatus() (que requerirá recibir el nuevo estado como parámetro). 

* OrderItem: Rompe la relación de muchos a muchos entre el pedido y el producto, detallando qué se compró en cada línea de la orden. 

* * Atributos: - quantity:int, - unitPrice:float, y - subtotal:float. Cada ítem referencia a un único (1) Product y a un único (1) Order. 

* * Método: - calculateSubtotal(), que internamente multiplicará la cantidad por el precio unitario. 

* Payment: Registra la transacción financiera del pedido. 

* * Relación: Un Order tiene exactamente un (1) Payment. 

* * Métodos: - processTransaction() y - verifyTransaction() (requerirán parámetros como el método de pago y el monto total). 

### 4. Interacción del Cliente 

* Review: Permite la retroalimentación. Une al usuario con un producto específico. 

* * Relaciones: Un User y un Product pueden tener de 0 a muchas (0..*) reseñas. 

* * Atributos: - rating:int (la calificación) y - comment:string. 
<img width="1032" height="1600" alt="image" src="https://github.com/user-attachments/assets/b8b2e177-6196-4787-8c79-2da3635ea124" />

## 4. **Diagrama de Arquitectura MVC** 
Este diagrama desglosa el viaje completo de los datos desde que el usuario de UrbanVibe Wear hace un clic hasta que ve el resultado, aplicando estrictamente los estándares de tu documento: 

### 1. Relación Cliente-Servidor 

* Rutas: Reciben la URL y tienen la responsabilidad única de conectarla con el método del controlador correspondiente. Está estrictamente prohibido que las rutas contengan lógica de negocio, validaciones o retornos directos a vistas. Se referencian usando la sintaxis de clase (String-based reference). 

### 2. Capa Controlador 

* El Puente: Es el puente entre lo que pide el usuario y los datos del sistema. Los métodos tienen tipados estrictos en sus parámetros. 

* Cero validaciones internas: El Controlador delega toda la responsabilidad de validar datos a un archivo externo llamado FormRequests para mantener el código que respire, limpio y evitar duplicidad (principio DRY). 

* Comunicación con la Vista: Una vez que el Controlador obtiene los datos del Modelo, los empaqueta y se los envía a la Vista utilizando obligatoriamente la variable estructurada $viewData como arreglo asociativo. 

### 3. Capa Modelo  

* Convenciones estrictas: Es la representación de tu diagrama de clases. Los modelos se nombran en singular usando PascalCase, y las variables deben llamarse igual que el modelo. 

* Encapsulamiento total: La interacción con los atributos privados  se hace únicamente a través de funciones accesoras (getters y setters). Si el modelo tiene la característica HasFactory, obligatoriamente debe tener un Factory relacionado. 

* Base de datos y ORM: Para comunicarse con la base de datos MySQL, el Modelo utiliza obligatoriamente Eloquent ORM. El uso de sentencias SQL crudas está prohibido, asegurando una carga dinámica óptima. 

* Nomenclatura de BD: Al mapear la base de datos, el ORM espera que las tablas estén en plural  y sus columnas escritas en formato snake_case. 

### 4. Capa Vista 

* Principio DRY: Ninguna vista repite estructura HTML; todas centralizan su diseño extendiendo de un Layout maestro. 

* Renderizado: Una vez que la Vista procesa el arreglo asociativo $viewData que le entregó el Controlador, el Servidor envía la Respuesta HTTP de vuelta al Cliente para que la página de UrbanVibe Wear se cargue en su pantalla. 

<img width="1147" height="598" alt="Arquitectura MVC" src="https://github.com/user-attachments/assets/1a5e0b71-2625-4e6f-b5fa-a5e71e688553" />
