Bloquear o eliminar únicamente las etiquetas `<script>` y `</script>` mediante una lista negra es una defensa inútil porque el problema real de un XSS es que el navegador sigue interpretando el texto del comentario como código HTML crudo en lugar de escaparlo como texto plano. 

En HTML existen decenas de otras etiquetas y atributos capaces de ejecutar código JavaScript de forma nativa, principalmente a través de manejadores de eventos como `onerror`, `onload` o `onmouseover`, y mediante el pseudoprotocolo `javascript:` en enlaces o marcos. Además, si el filtro simplemente borra la palabra `<script>` en una sola pasada sin hacerlo de forma recursiva, un atacante podría incluso reconstruir la etiqueta enviando `<scr<script>ipt>`, haciendo que el propio filtro arme la etiqueta válida al borrar la del medio.

### Payloads para ejecutar código sin usar `<script>`

* `<img src="x" onerror="alert(document.cookie)">`
  Este payload inserta una etiqueta de imagen con una ruta inválida. Cuando el navegador lee el comentario e intenta cargar la imagen `x`, la carga falla inmediatamente y dispara el evento `onerror`, ejecutando el código JavaScript de forma automática sin que el usuario tenga que interactuar con la página.

* `<svg onload="alert(document.domain)">`
  Utiliza la etiqueta de gráficos vectoriales `<svg>`, la cual permite ejecutar el evento `onload` en el momento exacto en que el navegador termina de cargar y dibujar el elemento dentro del DOM.

* `<a href="javascript:alert(1)">Hacer clic aquí</a>`
  En lugar de usar eventos, este payload aprovecha una etiqueta de enlace común e inyecta código directamente dentro del atributo `href` usando el pseudoprotocolo `javascript:`, el cual se ejecuta cuando cualquier usuario que lee los comentarios hace clic en el enlace.
