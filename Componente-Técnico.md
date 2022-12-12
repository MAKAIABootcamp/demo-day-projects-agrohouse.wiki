## Tecnologías y Herramientas Implementadas
* React JS
* React Router
* React Hook Form
* Redux Toolkit
* Yup
* Sweet Alert 2
* Sass
* Material UI
* Boostrap
* Firebase
* Firestore
* React Google Maps API
* Dayjs
## Características
### Ingreso y registro
Los usuarios tienen la posibilidad de ingresar y registrarse usando su correo y contraseña o con los dos proveedores que están habilitados, en este caso, Facebook y Google.
### Visualización de productos
El usuario puede ver los productos que han sido registrados por otros usuarios, estos productos tienen nombre, tipo de producto, region en la que fueron cultivados o fabricados, cantidad y precio. Para poder ver los productos no es indispensable que el usuario esté logeado.
### Visualización de eventos
Los usuarios tendrán acceso a los diferentes eventos creados por los campesinos, he de aclarar que tanto usuarios que no ingresaron productos como aquellos que si lo hicieron tendrán acceso a todas las funcionalidades. Estos eventos están compuestos por, nombre del evento, region de la cual provienen los productos allí expuestos, ubicación en la que se realizará el evento y la fecha de este.
### Creación de producto
Esta funcionalidad solo se desbloqueara para los usuarios que han ingresado con alguno de los proveedores anteriormente mencionados, esta parte está disponible en el menú del usuario en la sección de Perfil, acá el usuario puede agregar sus productos para ser expuestos a los demás usuarios, para esto se contara con un modal con un formulario en el cual ingresará el nombre del producto, tipo de producto, region de donde proviene este, precio y una imagen.
### Actualización y eliminación de producto
Al crear un producto la carta que aparece en el perfil del usuario tendrá habilitado dos botones, uno para actualizar, en el que se habilitara un formulario para que la información de este sea actualizada, y otro para eliminar, cuando se de click a este botón saltará un pop up preguntándole al usuario si está seguro de realizar está acción.
### Actualización de la información del usuario
Esta funcionalidad se encuentra en el menú del usuario sección de Perfil, junto con la creación de producto, para esta función se habilita un modal con un formulario en el cual el usuario puede actualizar su nombre, correo y foto de pefil.
### Eventos
Como en la sección de crear productos, esta funcionalidad solo se habilitará al usuario en el momento que inicie sesión, este apartado se encuentra en el menú de usuario, Mis Eventos, en esta se listarán los eventos que haya creado el usuario, adicionalmente habrá un botón que lo redireccionara a una pagina en la que puede crear un evento en el cual va a dar a conocer sus productos.
### Creación de evento
En esta funcionalidad se habilitará un formulario en el cual el usuario ingresara el nombre del evento, lugar del que provienen los productos que se expondrán en este, fecha, y una ubicación, para la ubicación se habilitó un Google Maps el cual se actualizará según la ubicación que ingrese el usuario, para esto el usuario debe darle click al botón VER UBICACIÓN, de lo contrario el mapa no se actualizará, si el usuario no le da al botón no es limitante para que el cree el evento, ya que la ubicación si será guardada.