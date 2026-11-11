Para mitigar de forma definitiva el riesgo de XSS no alcanza con filtrar palabras sueltas, sino que se debe aplicar una estrategia de defensa en profundidad combinando la neutralización de los datos en el código con restricciones de ejecución en el navegador:

### 1. Output Encoding a nivel de código

La primera barrera consiste en transformar todos los caracteres especiales que provienen del usuario en entidades HTML seguras justo antes de mostrarlos en pantalla. De esta forma, caracteres que tienen un significado estructural para el navegador como `<`, `>`, `"` o `'` se convierten respectivamente en `&lt;`, `&gt;`, `&quot;` y `&#x27;`. 

Al hacer esta codificación según el contexto donde se va a insertar el dato, el navegador entiende que debe dibujar esos símbolos literalmente como texto plano visible para el usuario y nunca interpretarlos como el inicio de una etiqueta HTML nueva ni como código JavaScript ejecutable.

### 2. Content Security Policy a nivel de cabeceras HTTP

Como segunda capa de seguridad, por si algún desarrollador olvida codificar una salida en alguna vista, se implementa la cabecera HTTP `Content-Security-Policy`. Esta cabecera le indica directamente al navegador desde qué orígenes tiene permitido cargar y ejecutar recursos como scripts, imágenes o conexiones de red.

Al configurar directivas estrictas como `script-src 'self'`, el navegador deshabilita por defecto la ejecución de cualquier código JavaScript en línea que haya sido inyectado en el HTML, bloqueando tanto etiquetas `<script>` como manejadores de eventos del estilo `onerror` u `onload`. Además, impide que el atacante pueda cargar scripts externos alojados en su propio servidor o enviar las cookies robadas hacia dominios no autorizados.
