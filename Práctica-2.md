# Documentación de mi Tienda Online
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P1/Wiki/Captura-tienda.jpg)
***

# ÍNDICE 

* [Manual de usuario](#1)

  * [Servidor Web](#2)

  * [Front-end](#3)

* [Funcionamiento](#4)

* [Mejoras](#5)

* [Licencia](#6)
***
<a name="1"></a>
# Manual de usuario

El objetivo de la práctica es mejorar la aplicación web de nuestra tienda online, añadiendo diversas opciones:
<a name="2"></a>
## Login
He implementado un botón para iniciar sesión en la página principal. Al pulsarlo te lleverá a `login.html`, donde encontramos un formulario que tenemos que rellenar con los datos establecidos en la base de datos (`tienda.json`

###  _Servidor HTTP Básico_
- Crea un servidor HTTP que escucha en el puerto 9090.

###  _Manejo de Solicitudes_
- Registra la URL de cada solicitud en la consola.

###  _Servir Archivos Estáticos_
- Sirve archivos específicos según la URL:
  - `/` sirve `index.html`.
  - `/producto1` sirve `Productos/Producto1/producto1.html`.
  - `/producto2` sirve `Productos/Producto2/producto2.html`.
  - `/producto3` sirve `Productos/Producto3/producto3.html`.
- Para otras URLs, intenta servir el archivo correspondiente a la ruta solicitada.

###  _Manejo de Tipos de Contenido (MIME Types)_
- Identifica y establece el tipo de contenido adecuado (HTML, JavaScript, CSS, imágenes, etc.) basado en la extensión del archivo solicitado.

###  _Manejo de Errores_
- Si el archivo solicitado no se encuentra, sirve una página de error 404 (`error.html`).
- Para otros errores del servidor, responde con un mensaje de error 500.

###  _Registro de Actividades en la Consola_
- Registra éxitos (`200 OK`) y errores (`404 Not Found`, `500 Internal Server Error`) en la consola para facilitar la monitorización y el diagnóstico de problemas.
<a name="3"></a>
## Front-end

Este front-end permite a los usuarios navegar visualmente por la página principal (`index.html`) de la tienda donde encontramos el logo de la misma en la parte superior y los tres productos que hay en venta. Si pulsamos sobre cualquier producto nos permitirá acceder a una página más detallada sobre este que contiene información sobre el vinilo como el nombre, artista, género, canciones y precio. 

Todas las páginas de los próductos cuenta con un archivo CSS común (`producto.css`) para mantener la misma estética en toda la página. Dentro de las páginas dedicadas a cada producto se puede volver a la página principal pulsando el logo de la tienda que se encuentra en la parte superior.
***
<a name="4"></a>
# Funcionamiento

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala `node.js` en tu ordenador.
2. Descarga el contenido de la carpeta [P1](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/tree/main/P1) del repositorio 
3. Abre un terminal en la carpeta descargada y ejecuta el comando `node tienda.js`.
4. Por último, una vez que la terminal muestre el mensaje `Server running at http://localhost:9090`, abre tu navegador y visita la dirección indicada.
***
<a name="5"></a>
# Mejora

He añadido el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.
***
<a name="6"></a>
# Licencia
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P0/licencia.png)
