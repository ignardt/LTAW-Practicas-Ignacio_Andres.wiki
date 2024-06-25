# Documentación de mi Tienda Online
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Captura.jpg)
***

# ÍNDICE 

* [Manual de usuario](#1)

  * [Login](#2)

  * [Búsqueda con autocompletado](#3)

  * [Carrito](#4)

  * [Proceso de compra](#5)

* [Funcionamiento](#6)

* [Mejoras](#7)

* [Licencia](#8)
***
<a name="1"></a>
# Manual de usuario

El objetivo de la práctica es mejorar la aplicación web de nuestra tienda online, la primera mejora ha consistido en crear una base de datos para la tienda llamada `tienda.json`, donde encontraremos valores relacionados con el resto de mejoras. Además, la información detallada de los productos se leera de esta base de datos. El resto de mejoras son las siguientes:
<a name="2"></a>
## Login
He implementado un botón para iniciar sesión en la esquina superior izquierda de la página principal. Al pulsarlo te llevará a `login.html`, donde encontramos un formulario que tenemos que rellenar con los datos establecidos previamente en la base de datos (`tienda.json`). Si los datos introducidos son correctos volveremos a la página principal y el botón de iniciar sesión se sustituirá por un texto que nos indica que usuario ha iniciado sesión. Los usuarios válidos son los siguientes:

* **root**:

  * **Nombre real**: Administrador

  * **Correo electrónico**: admin@tienda.com

  * **Contraseña**: 1234

* **usuario1**:

  * **Nombre real**: Ignacio

  * **Correo electrónico**: ignacio.andres@tienda.com

  * **Contraseña**: 1234

Si el usuario o la contraseña no son válidos aparecerá un mensaje de error. Por último, una vez que hayamos iniciado sesión también aparecerá un botón para cerrarla.

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-login.gif)
<a name="3"></a>
## Búsqueda con autocompletado
He añadido en el centro de la página principal una barra de búsqueda que al escribir 3 o más caracteres te sugiere aquel producto cuyo nombre coincida con esas letras. Si pulsamos en la sugerencia y le damos al botón de **Buscar** nos llevará a la página de ese producto.

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-login.barra)
<a name="4"></a>
##  Carrito
En la esquina superior derecha de la página principal ahora tenemos una imagen de un carrito que al pulsarla nos llevará a `carrito.html` donde podremos ver los productos que hayamos añadido a este y vaciar el carrito. Los productos se añaden desde las páginas específicas de cada producto al pulsar sobre el botón con la misma imagen de carrito que tenemos en la parte superior.

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-carrito.gif)
<a name="5"></a>
##  Proceso de compra
En `carrito.html` también encontramos el botón **Finalizar Compra**, que al pulsarlo nos llevará a `checkout.html` donde tendremos que introducir nuestros datos bancarios. Una vez rellenado este formulario pulsaremos el botón **Realizar Pago** y el pedido se habrá realizado. Los pedidos finalizados se almacenarán en la base de datos (`tienda.json`).

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-pago.gif)
***
<a name="6"></a>
# Funcionamiento

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala `node.js` en tu ordenador.
2. Descarga el contenido de la carpeta [P2](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/tree/main/P2) del repositorio 
3. Abre una terminal en la carpeta descargada y ejecuta el comando `node tienda.js`.
4. Por último, una vez que la terminal muestre el mensaje `Server running at http://localhost:9090`, abre tu navegador y visita la dirección indicada.
***
<a name="7"></a>
# Mejoras

* **Contraseña**: como ya hemos visto en la explicación de la función de Login, a parte de introducir el nombre de usuario para iniciar sesión también es necesario introducir su contraseña correspondiente para que el inicio de sesión de realice con éxito.

* **Control de Stock**: he añadido un control de stock para que no puedas añadir un producto al carrito si su stock es de 0.

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-stock.gif)

* **Pedidos Pendientes**: si has iniciado sesión como Administrador (usuario: **root**), aparecerá un botón a la derecha de la barra de búsqueda que al pulsarlo nos llevará a `pedidos.html`, donde podremos ver los pedidos realizados.

![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P2/Wiki/Video-pedidos.gif)

* **Precio de Compra**: mientras realizas el pago del pedido se indica el coste total de este. Este valor también se guarda en la base de datos y se puede ver si pulsamos el botón de la anterior mejora.
***
<a name="8"></a>
# Licencia
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P0/licencia.png)
