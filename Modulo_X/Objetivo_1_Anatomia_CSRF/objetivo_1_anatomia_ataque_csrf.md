Un ataque CSRF ocurre cuando un sitio web externo engaña al navegador de un usuario autenticado para que ejecute una acción no deseada en una aplicación legítima donde tiene una sesión activa.

El flujo comienza cuando la víctima inicia sesión normalmente en una aplicación como su banco y el servidor le guarda una cookie de sesión en el navegador. Sin haber cerrado esa sesión, el usuario entra a una página controlada por el atacante que tiene incrustada una petición oculta apuntando al banco, por ejemplo mediante un formulario que se envía automáticamente con JavaScript o una etiqueta `<img src="https://banco.com/transferir?destino=atacante&monto=1000">`. 

El fallo de seguridad se produce por el comportamiento automático de los navegadores con las cookies: por diseño, cada vez que el navegador hace una petición HTTP hacia un dominio, adjunta automáticamente todas las cookies que tenga guardadas para ese servidor, sin importar desde qué página web se disparó la petición. Como el backend del banco recibe la petición con una cookie de sesión auténtica y no valida la intención del usuario, asume que fue la propia víctima quien pidió la transferencia y la ejecuta.

### Mitigación mediante el atributo `SameSite`

El atributo `SameSite` en la configuración de la cookie corta este vector de raíz porque le indica al navegador si tiene permiso para adjuntar esa cookie cuando la petición se origina desde un sitio externo:

* `SameSite=Strict`: Es el modo más restrictivo. El navegador no envía la cookie en ninguna petición que venga desde un dominio externo, ni siquiera cuando el usuario hace clic manualmente en un enlace que lleva hacia la aplicación.
* `SameSite=Lax`: Es el valor que equilibra seguridad y navegación normal. El navegador bloquea el envío de la cookie en todas las peticiones cruzadas que ocurren en segundo plano o que modifican estado, como envíos de formularios `POST`, peticiones `fetch` o cargas de imágenes `<img>`, pero sí permite adjuntar la cookie cuando el usuario navega activamente haciendo clic en un enlace `GET` directo hacia el sitio.
