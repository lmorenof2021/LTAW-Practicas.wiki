# Pactica 3. Websockets: Chat

## Especificaciones
Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en nodejs, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat

Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P3. Si haces mejoras, índicalas explícitamente en la documentación
Mejoras

## Mejoras
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Incluir sonidos cuando se reciben mensajes
* Permitir que los usuarios tengan nicknames
* Añadir la funcionalidad de "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados
* Mensajes directos entre usuarios

## Documentación técnica
He creado un chat con websockets en node.js. Diferentes usuarios se podrán ir conectando al chat y hablar entre ellos. Cada vez que se conecte un usuario se le dará la bienvenida y el resto de usuarios ya conectados recibirán un mensaje indicando que alguien nuevo se ha unido. Hay una serie de comandos que manejará el servidor. Cuando un usuario escribe uno de estos comandos _/help_, _/list_, _/hello_ y _/date_, solo a ese usuario le aparecerá el comando que ha enviado y su respuesta del servidor. Si se escribe otro comando que no esté en la lista, saldrá un mensaje de comando incorrecto.

## Módulos
Se ha usado la biblioteca **socket.io** para el intercambio de datos entre clientes y servidor. Además, se ha usado el paquete **express** de Node.
Las dependencias usadas son:
```
{
  "dependencies": {
    "colors": "^1.4.0",
    "express": "^5.1.0",
    "socket.io": "^4.8.1"
  }
}
```
## Mejoras implementadas
Se ha implementado la mejora de _Usuario escribiendo..._.
Para ello se ha implementado en el **servidor** lo siguiente:
```
//--Evento cuando un usuario está escribiendo
  socket.on('typing', () => {
    socket.broadcast.emit('userTyping'); 
  });
```
En el **cliente**:
```
/--Emitir que estás escribiendo
msg_entry.addEventListener('input', () => {
  socket.emit('typing');
});
```
```
//--Recibir evento typing para cuando alguien está escribiendo
socket.on('userTyping', () => {
  typingDiv.style.display = 'block';

  clearTimeout(window.typingTimeout);
  window.typingTimeout = setTimeout(() => {
    typingDiv.style.display = 'none';
  }, 1500);
});
```
Y se ha tenido que añadir en el **HTML**:
```
<div id="typingIndicator" style="display: none;">Usuario escribiendo...</div>
```  
