## Portada
![](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/blob/main/P0/Informacion/Portada.png)

## Índice de contenido
* [Asignatura](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1cticas)
  * [Presentación](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#presentaci%C3%B3n)
  * [Competencias](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#competencias)
* [Prácticas](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1cticas)
  * [Práctica 1: Node.js](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1ctica-1-nodejs)
  * [Práctica 2: Interacción cliente-servidor](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1ctica-2-interacci%C3%B3n-cliente-servidor)
  * [Práctica 3: Websockets](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1ctica-3-websockets)
  * [Práctica 4: Electron](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#pr%C3%A1ctica-4-electron)
* [Licencias](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/wiki/Home/_edit#licencias)

## Asignatura
### Laboratorio de tecnologías audiovisuales en la web.
#### Presentación
Esta asignatura tiene por objetivo que el alumno aprenda a desarrollar aplicaciones web que involucren contenidos multimedia.
Para lograrlo será necesario abordar, por un lado, las técnicas habituales de desarrollo web, incluyendo aspectos relativos a
arquitectura, protocolos, formatos, lenguajes y entornos de programación haciendo énfasis en el lado del servidor y los
mecanismos de interacción entre cliente y servidor como los WebSockets. Por otro lado, se estudiarán los mecanismos y
tecnologías que permiten la inclusión de contenidos multimedia interactivos en aplicaciones web.
La asignatura presenta aspectos teóricos a través de un conjunto de lecciones de caracter fundamental en las que el alumno
deberá asimilar conceptos básicos así como comprender los elementos esenciales de tecnologías como HTML5, Django,
NodeJS, WebRTC, WebSockets o Electron. Se propondrán trabajos de caracter práctico en los que los alumnos deberán
aplicar los fundamentos adquiridos para el desarrollo de aplicaciones web interactivas con soporte multimedia.
#### Competencias
Conocimiento de materias básicas y tecnologías, que le capacite para el aprendizaje de nuevos métodos y tecnologías,
así como que le dote de una gran versatilidad para adaptarse a nuevas situaciones.

Capacidad de resolver problemas con iniciativa, toma de decisiones, creatividad, y de comunicar y transmitir
conocimientos, habilidades y destrezas, comprendiendo la responsabilidad ética y profesional de la actividad del ingeniero
técnico de telecomunicación.

## Prácticas
### Práctica 1: Node.js
Crear una aplicación web que sea una tienda on-line. Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas

Si has incluido mejoras, indícalo explícitamente en la documentación

##### Servidor web
El servidor web se debe implementar utilizando nodejs. Se deben utilizar explícitamente los módulos http y fs, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe eschucar en el puerto 9000*. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página html de error

##### Front-end
La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal

### Práctica 2: Interacción cliente-servidor
Ampliar la tienda on-line de la práctica 1 para incluir las nuevas características que se indican en los siguientes apartados. Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P2. Si haces mejoras, índicalas explícitamente en la documentación

Base de datos en fichero JSON
La tienda deberá tener una base de datos implementada en el fichero tienda.json. Debe contener los siguientes datos:

* Usuarios: Todos los usuarios registrados en la tienda. Debe haber al menos dos: el usuario root y un usuario normal. Cada usuario tiene un nombre (el que se usa para el login), un nombre real y una dirección de correo

* Productos: Todos los productos disponibles en la tienda. Para cada producto, al menos se deberá tener la siguiente información: nombre, descripción, precio y cantidad en stock

* Pedidos: Registro de los pedidos realizados. Cada pedido contiene la siguiente información: nombre de usuario, dirección de envío, numero de la tarjeta y una lista con los nombres de los productos comprados (Supondremos que la cantidad es siempre 1 para simplificar).

### Práctica 3: Websockets
Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha
Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación.

### Práctica 4: Electron
Convertir el servidor de Chat de la práctica 3 en una aplición Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados
La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

En la versión básica de la aplicación no hace falta que esté empaquetada. Basta con que arranque al ejecutar npm start
## Licencia

![](https://github.com/jorgegragon/2020-2021-LTAW-Practicas/blob/main/P0/Licencia/Licencia.png)