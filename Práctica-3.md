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
El archivo `server.js` gestiona la lógica del servidor para una aplicación de chat en tiempo real. Sus funciones principales son:

1. **Configuración del servidor**: Utiliza Express para servir archivos estáticos y crea un servidor HTTP con Socket.IO para manejar las conexiones de los clientes.
2. **Gestión de usuarios**: Mantiene un registro de los usuarios conectados y sus identificadores de socket.
3. **Manejo de conexiones y desconexiones**: Escucha los eventos de conexión y desconexión de los usuarios, actualizando la lista de usuarios conectados y enviando mensajes de bienvenida o despedida.
4. **Recepción y retransmisión de mensajes**: Escucha los mensajes enviados por los usuarios y los retransmite a todos los clientes conectados.
5. **Comandos del chat**: Maneja comandos específicos enviados por los usuarios, como `/help`, `/list`, `/hello`, y `/date`, proporcionando respuestas adecuadas.
<a name="4"></a>
## Cliente
El archivo `chat.js` gestiona la interfaz de usuario y la interacción del cliente en una aplicación de chat en tiempo real. Se encarga de:

1. **Conexión con el servidor**: Inicializa la conexión con el servidor mediante Socket.IO y almacena el ID del socket del cliente.
2. **Ingreso al chat**: Permite a los usuarios ingresar al chat con un nombre de usuario, oculta la pantalla de inicio y muestra el contenedor del chat.
3. **Recepción de mensajes**: Escucha los mensajes entrantes del servidor y los muestra en la interfaz del usuario, clasificándolos como mensajes propios, de otros usuarios o del servidor.
4. **Actualización de la lista de usuarios**: Actualiza la lista de usuarios conectados en la interfaz cada vez que hay un cambio en los usuarios conectados.
5. **Envío de mensajes**: Envía mensajes al servidor cuando el usuario envía uno desde la interfaz.
***
<a name="5"></a>
# Front-end

Al cargar la página nos aparece un formulario para introducir el nombre de usuario que queremos tener. Una vez introducido ya nos muestra la página principal que consta del logo en la parte superior, un recuadro en la parte izquierda que muestra los usuarios conectados y por último, un recuadro en la parte derecha donde se muestran los mensajes del chat.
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