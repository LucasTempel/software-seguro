Si bien sqlmap es una herramienta muy potente para detectar y explotar inyecciones SQL de forma automática, existen problemas para detectar sqli por su mismo funcionamiento. por ejemplo, sqlmap envía ráfagas de peticiones con payloads predefinidos y compara la respuesta inmediata del servidor. Cuando la aplicación tiene controles de flujo o validaciones dinámicas en el medio, la herramienta suele fallar porque no entiende el contexto de cómo funciona el sistema. Y esto en escenarios concretos, como los flujos con tokens CSRF dinámicos o las protecciones por límite de peticiones y WAFs, donde la automatización se queda corta y hace que el pentester lo analice manualmente:

### Flujos con tokens Anti-CSRF dinámicos

Muchas aplicaciones actuales protegen sus formularios y endpoints usando tokens CSRF que cambian en cada petición. 

Cuando ponemos a correr sqlmap sobre una petición capturada, la herramienta intenta disparar cientos de pruebas seguidas reutilizando los mismos datos de la petición original. La primera petición puede llegar a pasar porque el token todavía era válido, pero a partir de la segunda el servidor rechaza todo devolviendo errores 403 Forbidden o 400 Bad Request porque ese token ya caducó. Como sqlmap recibe siempre el mismo error de bloqueo antes de llegar siquiera a la consulta SQL, termina asumiendo que el parámetro no es vulnerable.

En cambio, si lo hacemos de forma manual con Burp Suite Repeater, Analizando cómo responde la aplicación, podemos pedir un token nuevo antes de cada intento y armar dos o tres payloads puntuales a mano para confirmar y explotar la inyección sin que el control de sesión lo bloquee.

### Bloqueos por Rate Limiting y filtros WAF

Otro caso muy común donde sqlmap falla es cuando el servidor cuenta con un WAF (como Cloudflare) o un límite estricto de peticiones por minuto (Rate Limiting). Como sqlmap trabaja por fuerza bruta enviando decenas de peticiones por segundo con firmas SQL muy conocidas para tantear el terreno, apenas arranca el escaneo dispara todas las alarmas del servidor. Al instante la IP queda bloqueada, empieza a devolver errores 429 Too Many Requests o salta un Captcha, haciendo que la herramienta pierda visibilidad por completo.

Desde Burp Suite Repeater, en cambio, probamos un carácter a la vez para ver cómo reacciona el backend. Si notamos que el WAF filtra cierta palabra como `UNION` o los espacios en blanco, podemos ir modificando el payload a mano en el momento (usando comentarios `/**/`, cambiando mayúsculas o codificando caracteres en URL-encode) hasta pasar el filtro en dos o tres envíos sin levantar alertas por volumen de tráfico.
