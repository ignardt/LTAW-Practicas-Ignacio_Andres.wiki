# Documentación de mi Electron App

***

# ÍNDICE 

* [Manual de usuario](#1)

* [Funcionamiento](#2)

* [Mejoras](#3)

* [Licencia](#4)
***
<a name="1"></a>
# Manual de usuario


***
<a name="2"></a>
# Funcionamiento

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala `node.js` en tu ordenador.
2. Descarga el contenido de la carpeta [P4](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/tree/main/P4) del repositorio 
3. Abre una terminal en la carpeta descargada y descarga las dependencias.

```html
<div style="position: relative; display: inline-block;">
    <pre id="code-block" style="display: inline-block; padding: 10px; background-color: #2d2d2d; color: white; border-radius: 5px;">npm install express http socket.io electron qrcode</pre>
    <button onclick="copyToClipboard()" style="position: absolute; right: 5px; top: 5px; padding: 5px 10px; border: none; border-radius: 3px; background-color: #4CAF50; color: white; cursor: pointer;">Copy</button>
</div>

<script>
function copyToClipboard() {
  const codeBlock = document.getElementById('code-block');
  const range = document.createRange();
  range.selectNode(codeBlock);
  window.getSelection().removeAllRanges(); 
  window.getSelection().addRange(range);
  document.execCommand('copy');
  window.getSelection().removeAllRanges();
  alert('Código copiado al portapapeles');
}
</script>

4. Por último, una vez que la terminal muestre el mensaje `Server running at http://localhost:9090`, abre tu navegador y visita la dirección indicada.
***
<a name="3"></a>
# Mejoras


***
<a name="4"></a>
# Licencia
![](https://github.com/ignardt/LTAW-Practicas-Ignacio_Andres/blob/main/P0/licencia.png)


