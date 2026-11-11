Intentar frenar una inyección SQL armando listas negras de palabras como `SELECT` o `UNION`, o simplemente escapando comillas simples, no soluciona el problema de raíz. Mientras el backend siga armando la consulta concatenando el texto que manda el usuario directamente dentro de la sentencia SQL, un atacante siempre va a encontrar una vuelta mediante codificaciones alternativas, comentarios o funciones equivalentes para romper la cadena y alterar la lógica de la consulta.

### Cómo funcionan las Consultas Parametrizadas a nivel de arquitectura

La solución definitiva son los Prepared Statements porque cambian la forma en que la aplicación se comunica con el motor de la base de datos, separando por completo el código de la consulta de los datos ingresados por el usuario en dos etapas distintas:

En una primera etapa de preparación, la aplicación envía al motor de la base de datos únicamente el esqueleto o plantilla de la sentencia SQL usando marcadores de posición como `?`, por ejemplo `SELECT * FROM usuarios WHERE usuario = ?`. En ese instante, el motor analiza la sintaxis, compila la sentencia y define el árbol lógico y el plan de ejecución de la consulta antes de conocer qué valor escribió el usuario.

En la segunda etapa de ejecución, el backend envía por separado el valor que ingresó el usuario para rellenar ese marcador de posición, y la base de datos ejecuta el plan que ya tenía compilado.


Esta arquitectura hace que la inyección sea imposible sin importar qué caracteres se envíen, porque cuando el dato del usuario llega a la base de datos en el segundo paso, la estructura lógica de la consulta ya está cerrada y compilada. 

El motor de base de datos ya no vuelve a interpretar ni compilar ese valor como código SQL ejecutable, sino que lo trata estrictamente como un dato literal. Si un atacante envía un payload como `admin' OR 1=1--`, la comilla no rompe la sentencia ni el `OR` agrega una nueva condición lógica; la base de datos simplemente va a buscar en la tabla si existe algún registro cuyo nombre de usuario sea literalmente el texto `admin' OR 1=1--`.
