# Práctica 4: Electron: Home Chat

## Especificaciones
Convertir el servidor de Chat de la práctica 3 en una aplicación Electron nativa. Debe tener una interfaz gráfica que muestre la siguiente información:

* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando (no valdría dejar la url "cableada" en una cadena)

En la versión básica de la aplicación no hace falta que esté empaquetada. Basta con que arranque al ejecutar npm star

## Mejoras
Puedes incluir las mejoras que consideres (¡Imaginación al poder!). No olvides indicarlas en la documentación. Algunas propuestas de mejoras:

* Empaquetado de la app, para el sistema operativo que uses
* Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada
* Mostrar más información del sistema: arquitectura, máquina, directorios...

## Documentación técnica
Al chat creado en la práctica 3, se le han añadido una interfaz gráfica que presente la información requerida, un mensaje de verificación de que se envía desde el proceso main y un botón de test.

## Mejoras implementadas
Como mejoras se ha añadido más información del sistema,la arquitectura y la plataforma. Estas se muestran a continuación de las demás.
