# Documentación de mi Chat Online

***

# ÍNDICE 

* [Introducción](#1)

* [Back-end](#2)

  * [Servidor](#3)

  * [Cliente](#4)

* [Front-end](#5)

* [Funcionamiento](#6)

* [Mejoras](#7)

* [Licencia](#8)
***
<a name="1"></a>
# Introducción

El objetivo de esta práctica es realizar una aplicación Web de Chat que permita a varios usuarios comunicarse a través del navegador.La aplicación está compuesta por un programa servidor en Node.js y un cliente web.
***
<a name="2"></a>
# Back-end

<a name="3"></a>
## Servidor

<a name="4"></a>
## Cliente

<a name="5"></a>
# Front-end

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