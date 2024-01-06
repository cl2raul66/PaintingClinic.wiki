### **Descripción:** 
**PaintingClinic.Share** es una biblioteca de clases integral diseñada para proporcionar las entidades y enumeradores necesarios para la gestión y optimización de las operaciones de un negocio de pintura automotriz. Esta biblioteca de clases permite a los usuarios manejar varios aspectos del negocio, desde la gestión de usuarios hasta la generación de informes.
### **Características principales:**
* **Gestión de Usuarios:** Define la entidad Usuario con atributos como ID de Usuario, Nombre, Contraseña, Rol. Se valida que el Nombre no esté vacío y que la Contraseña tenga un formato seguro.
* **Gestión de Contactos:** Define la entidad Contacto con atributos como ID de Contacto, Nombre, Dirección, Teléfono, Email, Tipo. Se valida que el Email tenga un formato de correo electrónico válido y que el Nombre no esté vacío.
* **Gestión de Pedidos:** Define la entidad Pedido con atributos como ID de Pedido, ID de Contacto, Fecha de Pedido, Estado de Pedido, Productos Pedidos, Total del Pedido. Un Pedido está asociado a un Contacto y a varios Productos.
* **Gestión de Productos:** Define la entidad Producto con atributos como ID de Producto, Nombre del Producto, Descripción del Producto, Precio del Producto, Cantidad en Inventario. Se valida que la Cantidad en Inventario no sea negativa.
* **Gestión de Ingresos:** Define la entidad Ingreso con atributos como ID de Ingreso, ID de Pedido, Fecha de Ingreso, Monto de Ingreso, Descripción de Ingreso. Un Ingreso está asociado a un Pedido.
* **Gestión de Gastos:** Define la entidad Gasto con atributos como ID de Gasto, Fecha de Gasto, Monto de Gasto, Descripción de Gasto.
* **Generación de Informes:** Define la entidad Informe con atributos como ID de Informe, Fecha de Informe, Tipo de Informe, Datos del Informe.
### **Enumeradores:**
Rol de Usuario: Define un enumerador para los roles de usuario (Repartidor, Operador, Supervisor, Administrador).
Estado de Pedido: Define un enumerador para los estados de los pedidos (Creado, En Proceso, Completado, Entregado).
Tipo de Contacto: Define un enumerador para los tipos de contacto (Cliente, Proveedor).
Tipo de Informe: Define un enumerador para los tipos de informes que los supervisores y administradores pueden generar.
### **Resumen:**
**PaintingClinic.Share** es una solución completa para definir las entidades y enumeradores necesarios para gestionar un negocio de pintura automotriz, permitiendo a los usuarios mantener un control eficiente sobre las operaciones diarias y tomar decisiones informadas basadas en datos precisos y actualizados. Las relaciones entre las entidades y las validaciones de datos son consideradas para asegurar la integridad y la seguridad de los datos.