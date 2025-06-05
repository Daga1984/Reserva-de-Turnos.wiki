Restricciones tecnológicas

El lenguaje base para el desarrollo será JavaScript, tanto en el frontend (con HTML/CSS + JS o algún framework JS como React) como en el backend (Node.js, si se implementa uno básico).
Al ser un proyecto con unas restriciones nme veo en la obligacion de usar un leguaje solicitado, a continuacion explicare con mas profundidad.

Lenguaje obligatorio: JavaScript
Solo puede usarse JavaScript como lenguaje de programación.

No se permiten otros lenguajes como Python, PHP, Java, etc.

**Implementado**: Todo el comportamiento de la app está hecho con JavaScript puro (vanilla JS).

2. Sin backend (servidor)
No se usa Node.js, Express, ni base de datos externa.

No hay API ni lógica del lado del servidor.

**Solución:** Se usa localStorage para persistir la información directamente en el navegador del cliente.

3. Sin frameworks de JS
No se usan frameworks como React, Angular o Vue.

Se prohíbe cualquier sistema de componentes, rutas o estados complejos.

**Cumplido**: La interfaz y la lógica están en un solo archivo .html usando solo funciones nativas de JS.

4. Sin base de datos externa
No se puede usar MongoDB, MySQL, PostgreSQL, etc.

No hay conexión con ningún sistema de almacenamiento remoto.

**Cumplido:** Se usa el almacenamiento local del navegador (localStorage), que es una solución simple para MVPs.

5. Uso limitado de librerías externas (opcional)
Para este parcial, probablemente no se permite importar librerías externas como jQuery o Bootstrap vía CDN.

****Cumplido**: El CSS y JS son propios y están escritos directamente sin dependencias.

 