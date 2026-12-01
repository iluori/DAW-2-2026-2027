\#\# Parte 3\. Documentación de las operaciones CRUD con cURL

\#\#\# 3.1. CREATE \- Crear un estudiante  
\#\#\#\# Descripción

Permite crear un nuevo estudiante en la colección \`students\` de nuestra API.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X POST "http\://localhost:4000/students" \-H "Content-Type: application/json" \-d '{"name":"Alberto","age":24}'  
\`\`\`

\#\#\#\# Explicación 

\- \-i: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \-X POS\`: indica que se utiliza el método HTTP POST para crear un nuevo recurso.  
\- \-H: permite enviar cabeceras HTTP.  
\- Content-Type: application/json: indica que los datos enviados están en formato JSON.  
\- \-d: contiene los datos del estudiante que queremos crear.

Se utiliza el método POST porque queremos añadir un nuevo estudiante a la colección.

\#\#\#\# Respuesta HTTP obtenida

\`\`\`http  
HTTP/1.1 201 Created  
X-Powered-By: Express  
Vary: Origin, X-HTTP-Method-Override, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
Access-Control-Expose-Headers: Location  
Location: http\://localhost:4000/students/8  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 47  
ETag: W/"2f-z2Zwxt9PH7XR/c7Tkmoel0ZCpwE"  
Date: Tue, 01 Dec 2026 15:27:25 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

{  
  "name": "Alberto",  
  "age": 24,  
  "id": 8  
}  
\`\`\`

\#\#\#\# Explicación del HTTP

201 Created indica que la petición se ha realizado correctamente y que se ha creado un nuevo recurso.  
El servidor ha asignado automáticamente el identificador 8 al estudiante Alberto.

\#\#\# 3.2. READ ALL \- Consultar todos los estudiantes   
\#\#\#\# Descripción

Permite consultar todos los estudiantes almacenados en la colección students.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X GET "http\://localhost:4000/students"  
\`\`\`

\#\#\#\# Explicación 

\- \-i: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \-X GET: indica que se utiliza el método HTTP GET para consultar los recursos.

Se utiliza el método GET porque queremos obtener información sin modificar los datos almacenados.

\#\#\#\# Respuesta HTTP obtenida

\`\`\`http  
HTTP/1.1 200 OK  
X-Powered-By: Express  
Vary: Origin, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 461  
ETag: W/"1cd-g5KOuetMmd6tzziPGSlJgbeZMYg"  
Date: Tue, 01 Dec 2026 15:29:46 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

\[  
  {  
    "id": 1,  
    "name": "Ana",  
    "age": 20  
  },  
  {  
    "id": 2,  
    "name": "Carlos",  
    "age": 22  
  },  
  {  
    "id": 3,  
    "name": "Lucía",  
    "age": 19  
  },  
  {  
    "id": 4,  
    "name": "Pablo",  
    "age": 21  
  },  
  {  
    "id": 5,  
    "name": "María",  
    "age": 23  
  },  
  {  
    "id": 6,  
    "name": "David",  
    "age": 20  
  },  
  {  
    "id": 7,  
    "name": "Laura",  
    "age": 22  
  },  
  {  
    "name": "Alberto",  
    "age": 24,  
    "id": 8  
  }  
\]  
\`\`\`

\#\#\#\# Explicación del HTTP

200 OK indica que la petición se ha realizado correctamente.  
El servidor devuelve un array en formato JSON con los ocho estudiantes almacenados en la colección.  
También se comprueba que Alberto  aparece correctamente con el identificador 8\.

\#\#\# 3.3. READ BY ID \- Consultar un estudiante por su ID  
\#\#\#\# Descripción

Permite consultar los datos de un estudiante concreto mediante su identificador.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X GET "http\://localhost:4000/students/1"  
\`\`\`

\#\#\#\# Explicación

\- \-i: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \-X GET: indica que se utiliza el método HTTP GET para consultar un recurso.  
\- /students/1: indica que queremos consultar al estudiante con identificador 1\.

Se utiliza el método GET porque queremos obtener los datos de un estudiante sin modificarlos.

\#\#\#\# Respuesta HTTP obtenida

\`\`\`http  
HTTP/1.1 200 OK  
X-Powered-By: Express  
Vary: Origin, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 43  
ETag: W/"2b-EtHdyv60VI8MIJL25bkiMNVKoDo"  
Date: Tue, 01 Dec 2026 15:30:57 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

{  
  "id": 1,  
  "name": "Ana",  
  "age": 20  
}  
\`\`\`

\#\#\#\# Explicación del HTTP

200 OK indica que la petición se ha realizado correctamente y que el estudiante solicitado existe.

El servidor devuelve un objeto JSON con los datos del estudiante con ID 1, cuyo nombre es Ana y tiene 20 años.

\#\#\# 3.4. UPDATE \- Actualizar todos los datos de un estudiante  
\#\#\#\# Descripción

Esta operación permite sustituir todos los datos de un estudiante existente mediante su identificador.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X PUT "http\://localhost:4000/students/1" \-H "Content-Type: application/json" \-d '{"name":"Ana García","age":21}'  
\`\`\`

\#\#\#\# Explicación 

\- \-i: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \-X PUT: indica que se utiliza el método HTTP PUT para actualizar completamente un recurso.  
\- \-H: permite enviar cabeceras HTTP.  
\- Content-Type: application/json: indica que los datos enviados están en formato JSON.  
\- \-d: contiene los nuevos datos del estudiante.  
\- /students/1: identifica al estudiante que queremos actualizar.

Se utiliza el método PUT porque queremos sustituir todos los datos del estudiante, manteniendo su identificador.

\#\#\#\# Respuesta HTTP real obtenida

\`\`\`http  
HTTP/1.1 200 OK  
X-Powered-By: Express  
Vary: Origin, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 52  
ETag: W/"34-c+sUP9aLqmXxod3Fe2PCH6keqGU"  
Date: Tue, 01 Dec 2026 15:34:11 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

{  
  "name": "Ana Garc�a",  
  "age": 21,  
  "id": 1  
}  
\`\`\`

\#\#\#\# Explicación del HTTP

200 OK indica que la petición se ha realizado correctamente y que el recurso se ha actualizado.  
El estudiante conserva su identificador 1 y su edad se ha actualizado a 21 años.  
Se observa un problema de codificación en el carácter acentuado del apellido García.

\#\#\# 3.5. PATCH \- Modificar parcialmente los datos de un estudiante   
\#\#\#\# Descripción

Esta operación permite modificar algunos datos de un estudiante sin sustituir toda su información. En este caso solo se modifica su edad.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X PATCH "http\://localhost:4000/students/1" \-H "Content-Type: application/json" \-d '{"age":22}'  
\`\`\`

\#\#\#\# Explicación 

\- \-i: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \-X PATCH: indica que se utiliza el método HTTP PATCH para modificar parcialmente un recurso.  
\- \-H: permite enviar cabeceras HTTP.  
\- Content-Type: application/json: indica que los datos enviados están en formato JSON.  
\- \-d: contiene únicamente el dato que queremos modificar, en este caso la edad.  
\- /students/1: identifica al estudiante que queremos modificar.

Se utiliza el método PATCH porque solamente queremos modificar la edad del estudiante, sin sustituir el resto de sus datos.

\#\#\#\# Respuesta HTTP obtenida

\`\`\`http  
HTTP/1.1 200 OK  
X-Powered-By: Express  
Vary: Origin, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 52  
ETag: W/"34-A/lq/C9B0eyfEa5xhUkMdgUTQfY"  
Date: Tue, 01 Dec 2026 15:34:49 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

{  
  "name": "Ana Garc�a",  
  "age": 22,  
  "id": 1  
}  
\`\`\`

\#\#\#\# Explicación del HTTP

200 OK indica que la petición se ha realizado correctamente y que el recurso se ha modificado.  
La edad del estudiante ha cambiado de 21 a 22 años, mientras que su nombre y su identificador permanecen iguales.  
Se mantiene el problema de codificación del apellido observado en la operación anterior.

\#\#\# 3.6. DELETE \- Eliminar un estudiante   
\#\#\#\# Descripción

Esta operación permite eliminar un estudiante de la colección students mediante su identificador.

\#\#\#\# Comando cURL

\`\`\`bash  
curl \-i \-X DELETE "http\://localhost:4000/students/7"  
\`\`\`

\#\#\#\# Explicación 

\- \`-i\`: muestra las cabeceras HTTP junto con el cuerpo de la respuesta.  
\- \`-X DELETE\`: indica que se utiliza el método HTTP DELETE para eliminar un recurso.  
\- \`/students/7\`: identifica al estudiante que queremos eliminar.

Se utiliza el método DELETE porque queremos eliminar un estudiante de la colección.  
\#\#\#\# Respuesta HTTP obtenida

\`\`\`http  
HTTP/1.1 200 OK  
X-Powered-By: Express  
Vary: Origin, Accept-Encoding  
Access-Control-Allow-Credentials: true  
Cache-Control: no-cache  
Pragma: no-cache  
Expires: \-1  
X-Content-Type-Options: nosniff  
Content-Type: application/json; charset=utf-8  
Content-Length: 2  
ETag: W/"2-vyGp6PvFo4RvsFtPoIWeCReyIC8"  
Date: Tue, 01 Dec 2026 15:35:43 GMT  
Connection: keep-alive  
Keep-Alive: timeout=5

{}  
\`\`\`

\#\#\#\# Explicación del HTTP

200 OK indica que la petición se ha realizado correctamente y que el recurso se ha eliminado.  
El servidor devuelve un objeto JSON vacío {} como respuesta a la eliminación del estudiante con identificador 7\.

\#\#\# 3.7. Comprobación final de las operaciones CRUD

Para comprobar que las operaciones se han realizado correctamente, se ha ejecutado nuevamente el siguiente comando:

\`\`\`bash  
curl \-i \-X GET "http\://localhost:4000/students"  
\`\`\`

El servidor ha devuelto el código de estado 200 OK.

Tras comprobar los resultados, se verifica que:  
\- Alberto ha sido creado con el identificador 8 y tiene 24 años.  
\- Los datos de Ana se han actualizado.  
\- La edad de Ana se ha modificado a 22 años.  
\- Laura, con identificador 7, ha sido eliminada.  
\- La colección contiene un total de siete estudiantes.

