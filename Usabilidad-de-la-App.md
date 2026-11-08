# Hito 2
## Pantallas Creadas
En el Hito 2 se mantuvieron las mismas pantallas del Hito 1, pero se incorporó persistencia local con Room. El cambio más importante es que el carrito ahora se mantiene al cerrar y volver a abrir la aplicación.

## Nombre: Login/Account
**Objetivo:** Identificar al usuario o permitir ingreso como invitado. La pantalla de perfil sigue siendo principalmente visual.
**Descripción de interacciones:** Ingreso como usuario o invitado. Después del login se redirige a la pantalla de cuenta.

<img width="366" height="816" alt="Captura de pantalla 2026-11-08 a la(s) 4 26 41 p m" src="https://github.com/user-attachments/assets/68c18526-ee3b-4c16-8046-0f1186dbfc86" />
<img width="368" height="816" alt="Captura de pantalla 2026-11-08 a la(s) 4 42 31 p m" src="https://github.com/user-attachments/assets/c8864efa-7cef-41c3-b768-bb5a1accfb3f" />


## Nombre: Home
**Objetivo:** Pantalla de bienvenida con productos destacados y ofertas.
**Descripción de interacciones:** El usuario puede buscar productos, ver destacados y navegar por el menú inferior. Los productos mostrados ahora pueden provenir de la base de datos local.

<img width="366" height="804" alt="Captura de pantalla 2026-11-08 a la(s) 4 29 35 p m" src="https://github.com/user-attachments/assets/fdd77cfc-5f30-4485-bc4e-25bbf6e55a6b" />

## Nombre: Catálogo
**Objetivo:** Mostrar el listado de productos almacenados localmente y permitir filtrarlos por categoría.
**Descripción de interacciones:** El usuario puede ver el detalle de un producto o agregarlo al carrito. El catálogo se alimenta desde Room.

<img width="367" height="818" alt="Captura de pantalla 2026-11-08 a la(s) 4 31 39 p m" src="https://github.com/user-attachments/assets/b69d78d4-ca19-4d96-b508-d5b5a049740f" />

## Nombre: Pantalla del Producto
**Objetivo:** Mostrar el detalle del producto (fotos, descripción y huella verde).
**Descripción de interacciones:** El usuario puede agregar el producto al carrito (ahora persistente), buscar otros productos o volver atrás.

<img width="365" height="815" alt="Captura de pantalla 2026-11-08 a la(s) 4 33 17 p m" src="https://github.com/user-attachments/assets/5a31c114-3c27-4054-9895-76a9fb3f1c25" />

## Nombre: Emprendedores
**Objetivo:** Mostrar la información de los emprendedores.
**Descripción de interacciones:** El usuario puede entrar al detalle de cada emprendedor. Los datos de emprendedores también se almacenan localmente.

<img width="368" height="816" alt="Captura de pantalla 2026-11-08 a la(s) 4 35 09 p m" src="https://github.com/user-attachments/assets/2c49ae1b-c024-4b45-9f03-ccec097c5fb6" />

## Nombre: Pantalla del Emprendedor
**Objetivo:** Mostrar la ficha del emprendedor, su historia y productos.
**Descripción de interacciones:** El usuario puede volver atrás o navegar por el menú inferior.

<img width="370" height="812" alt="Captura de pantalla 2026-11-08 a la(s) 4 36 17 p m" src="https://github.com/user-attachments/assets/d24550be-63ec-477a-a50d-45ff1e9cc7d0" />

## Nombre: Huella Verde
**Objetivo:** Mostrar la información de nuestro diferenciador clave, la huella verde.
**Descripción de interacciones:** No esta implementado, solo contiene texto.
<img width="366" height="812" alt="Captura de pantalla 2026-11-08 a la(s) 4 38 16 p m" src="https://github.com/user-attachments/assets/026c2842-69c7-417d-8c0d-546869500a3c" />

## Nombre: Compromisos
**Objetivo:** Mostrar la información de nuestros compromisos.
**Descripción de interacciones:** No esta implementado, solo contiene texto.
<img width="366" height="817" alt="Captura de pantalla 2026-11-08 a la(s) 4 39 29 p m" src="https://github.com/user-attachments/assets/eb32dfd3-d76b-4d54-9dcf-56b56ab35286" />

## Nombre: Carro
Objetivo: Visualizar y gestionar los productos del carrito. Ahora el carrito es persistente gracias a Room.
Descripción de interacciones: 
- El usuario puede modificar cantidades o eliminar productos.
- Los productos se mantienen aunque se cierre la aplicación.
- El flujo de envío y pago sigue siendo solo visual (sin validación real ni pago).
<img width="367" height="814" alt="Captura de pantalla 2026-11-08 a la(s) 4 41 14 p m" src="https://github.com/user-attachments/assets/057e408f-169c-42ff-b73c-bcbd16563ba2" />
<img width="363" height="817" alt="Captura de pantalla 2026-11-08 a la(s) 4 41 23 p m" src="https://github.com/user-attachments/assets/ba51dd31-20da-4a8c-9ff0-3e6b1f554f17" />
<img width="368" height="815" alt="Captura de pantalla 2026-11-08 a la(s) 4 41 31 p m" src="https://github.com/user-attachments/assets/56d565ea-f4b4-4fa1-8708-6ca0edc4e1f0" />


***

# Hito 1

## Pantallas Creadas
## Nombre: Login/Account
**Objetivo:** Sirve para identificar al usuario (correo y contraseña) y permite el ingreso como invitado, en el perfil permitirá ver pedidos, e información, solo implementado en capa visual.
**Descripción de interacciones:** El usuario puede iniciar sesión o entrar como invitado. Después del ingreso se redirige a la pantalla de perfil/cuenta.

[[https://github.com/bioqu/imagenes/blob/main/Login.png]]
[[https://github.com/bioqu/imagenes/blob/main/Cuenta.png]]


## Nombre: Home
**Objetivo:** Sirve de bienvenida al usuario a la aplicación, que muestre productos destacados y muestre información de los productores.
**Descripción de interacciones:** En home tienes acceso a buscar productos, ver los productos recientes o populares, y acceso al menú inferior donde puedes ir al catálogo, nosotros o carro.

[[https://github.com/bioqu/imagenes/blob/main/Home.png]]

## Nombre: Catálogo
**Objetivo:** Muestra los productos mockup de la aplicación Buen Origen donde se pueden filtrar según su categoría.
**Descripción de interacciones:** En Catálogo podemos ingresar a la pantalla individual de cada producto o agregarlo directamente desde ahí. Tenemos acceso a buscar productos y al menú inferior, mencionado en HOME.

[[https://github.com/bioqu/imagenes/blob/main/Catalogo.png]]

## Nombre: Pantalla del Producto
**Objetivo:** Pantalla individual de cada producto, donde podemos ver otras fotos, leer su descripción o su huella verde.
**Descripción de interacciones:** Tenemos acceso al menú inferior descrito en Home, podemos agregar el producto al carro, buscar otro producto o volver a la pantalla anterior.

[[https://github.com/bioqu/imagenes/blob/main/PaginaProducto.png]]

## Nombre: Nosotros
**Objetivo:** Podemos ver información acerca de los emprendedores, su compromiso por tener productos sustentables y la ficha de cada emprendedor.
**Descripción de interacciones:** En Nosotros podemos ingresar a la pantala individual de cada emprendedor, y tenemos acceso al menú inferior, mencionado en HOME.

[[https://github.com/bioqu/imagenes/blob/main/Nosotros.png]]

## Nombre: Pantalla del Emprendedor
**Objetivo:** Pantalla individual de cada emprendedor, donde podemos ver otras fotos, leer acerca de su historia o los productos que tienen en la Buen Origen y su huella verde. La huella verde se mide según un indicador de llenado que es solo un indicador visual para esta entrega.
**Descripción de interacciones:** Tenemos acceso al menú inferior descrito en Home y volver a la pantalla anterior.

[[https://github.com/bioqu/imagenes/blob/main/PaginaEmprendedor.png]]

## Nombre: Carro
Objetivo: Pantalla de carro que contiene tres pantallas, la primera para ver los productos en ella, la segunda para ingresar los datos de envío y la última para elegir el método de compra.
Descripción de interacciones: 
* Primera pantalla: Podemos volver a la pantalla anterior, modificar la cantidad de ítems de cada producto o eliminar los productos del carro.
* Segunda pantalla: Podemos volver a la pantalla anterior o ingresar los datos y continuar al método de pago, no hay chequeo de datos de despacho; es solo visual.
* Tercera pantalla: Podemos volver a la pantalla anterior, tiene un menú donde se elige el método de pago y se procede al pago, nuevamente es solo una implementación visual.

[[https://github.com/bioqu/imagenes/blob/main/Carrito.png]]