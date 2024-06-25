# Documentación de mi Electron App
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P4/Wiki/Captura.jpg)
***

# ÍNDICE 

* [Manual de usuario](#1)

* [Funcionamiento](#2)

* [Mejoras](#3)

* [Licencia](#4)
***
<a name="1"></a>
# Manual de usuario

El objetivo de esta práctica es transformar el chat desarrollado en la Práctica 3 en una aplicación nativa utilizando Electron. La interfaz gráfica incluirá la versión de Node.js, la de Electron y la de Chrome. También muestra la URL a la que los clientes deben conectarse para chatear.
***
<a name="2"></a>
# Funcionamiento

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala `node.js` en tu ordenador.
2. Descarga el contenido de la carpeta [P4](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/tree/main/P4) del repositorio 
3. Abre una terminal en la carpeta descargada y descarga las dependencias: `npm install express http socket.io electron qrcode`
4. Por último, escribe en un terminal `npm run server` para iniciar el servidor y en otro terminal `npm start` para abrir directamente Electron. Si quieres acceder al chat solo tienes que copiar la URL indicada en la aplicación y buscarla en el navegador.
***
<a name="3"></a>
# Mejoras

He añadido la siguiente información adicional del sistema: 

- **Platform**: La plataforma del sistema operativo (por ejemplo, `linux`, `darwin`, `win32`).
- **Architecture**: La arquitectura del sistema (por ejemplo, `x64`, `arm`).
- **Hostname**: El nombre del host del sistema.
- **Home Directory**: El directorio de inicio del usuario.
- **Temporary Directory**: El directorio temporal del sistema.
- **System Uptime**: El tiempo de actividad del sistema en minutos.

***
<a name="4"></a>
# Licencia
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P0/licencia.png)
