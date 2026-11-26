Una vulnerabilidad de Server-Side Request Forgery ocurre cuando una aplicación web recibe una URL por parte del usuario para buscar un recurso externo, como cargar una imagen desde un enlace o generar una vista previa, pero no valida a qué dirección IP o dominio está apuntando. Esto le permite a un atacante usar al servidor backend como un proxy para hacer peticiones hacia servicios de su propia red interna que no están expuestos a internet.

### El impacto de consultar `169.254.169.254` en AWS

En entornos de nube como Amazon Web Services, la dirección IP de enlace local `169.254.169.254` corresponde al servicio interno de metadatos de la instancia, conocido como IMDS. Este servicio solo responde a peticiones que nacen desde adentro de la propia máquina virtual y nunca puede ser consultado desde afuera. Sin embargo, si el atacante explota el SSRF enviando una petición hacia ese destino, quien hace el `GET` es el propio servidor de AWS a sí mismo, por lo que el servicio de metadatos le responde sin bloqueos y la aplicación vulnerable termina mostrándole el resultado al atacante.

### Información sensible que busca extraer el atacante

Además de poder leer información interna sobre la arquitectura, como identificadores de red, direcciones IP privadas o scripts de inicio de la máquina, el objetivo más crítico del atacante es apuntar a la ruta `http://169.254.169.254/latest/meta-data/iam/security-credentials/` para robar las credenciales temporales del rol de IAM asignado al servidor.

Al consultar el nombre del rol en ese endpoint, el servicio devuelve un objeto JSON con tres valores críticos: el `AccessKeyId`, el `SecretAccessKey` y el `Token` de sesión temporal. Con estas llaves en su poder, el atacante puede configurar la consola de AWS en su propia computadora y autenticarse directamente contra la infraestructura de la empresa con los mismos permisos que tiene el servidor, pudiendo descargar bases de datos, leer buckets de S3 privados o escalar privilegios dentro de la nube.
