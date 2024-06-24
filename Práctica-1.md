# Documentación de mi Tienda Online
***

## ÍNDICE 

* [Manual de usuario](#1)

* [Funcionamiento](#DT)

* [Mejoras](#Enlaces)

* [Licencia](#Licencia)
***
# Resumen de las funcionalidades del archivo `tienda.js`

## Servidor HTTP Básico
- Crea un servidor HTTP que escucha en el puerto 9090.

## Manejo de Solicitudes
- Registra la URL de cada solicitud en la consola.

## Listar Archivos del Directorio Actual
- Si la URL solicitada es `/ls`, el servidor genera una página HTML con una lista de archivos en el directorio actual y la devuelve al cliente.

## Servir Archivos Estáticos
- Sirve archivos específicos según la URL:
  - `/` sirve `index.html`.
  - `/producto1` sirve `Productos/Producto1/producto1.html`.
  - `/producto2` sirve `Productos/Producto2/producto2.html`.
  - `/producto3` sirve `Productos/Producto3/producto3.html`.
- Para otras URLs, intenta servir el archivo correspondiente a la ruta solicitada.

## Manejo de Tipos de Contenido (MIME Types)
- Identifica y establece el tipo de contenido adecuado (HTML, JavaScript, CSS, imágenes, etc.) basado en la extensión del archivo solicitado.

## Manejo de Errores
- Si el archivo solicitado no se encuentra, sirve una página de error 404 (`error.html`).
- Para otros errores del servidor, responde con un mensaje de error 500.

## Registro de Actividades en la Consola
- Registra éxitos (`200 OK`) y errores (`404 Not Found`, `500 Internal Server Error`) en la consola para facilitar la monitorización y el diagnóstico de problemas.
