# Práctica 1. Node.js: Tienda Básica

# DOCUMENTACIÓN TÉCNICA
He creado una tienda de posters llamada "LA TIENDA DE LOS POSTERS" con javascript en Node.js. Tiene disponibles 4 productos, y cada producto tiene un boton de "Ver más", donde al pulsar, nos llevará a una págin estática en la que aparecerá más información sobre ese producto.
Si se solicita un recurso que no está disponible, te reedigirá a una página de error, en la que habrá un botón que al pulsar te llevará de nuevo a la página principal.

## Servidor web
Se encuentra en el programa **tienda.js**, dentro de P1.
**1. Módulos usados:** 
```
const http = require('http');
const fs = require('fs');
const path = require('path');
```
**2. Puerto usado:**
```
const PORT = 8001;
```
**3. Lectura de archivos y manejo de errores:**
Se encarga de la lectura de archivos del sistema. Si no se lee correctamente un archivo nos imprimirá un mensaje de error y se enviará al cliente una respuesta de error 500 y un mensaje indicando que hubo un error al cargar el archivo. Si la lectura se hace correctamente, se envía un mensaje al cliente de 200, indicando que se recibió y se envía el contenido del archivo.
```
const serverFile = (res, filePath, contentType) => {
    fs.readFile(filePath, (err, content) => {
        if (err) {
            console.error('Error al leer el archivo:', err);
            res.writeHead(500);
            res.end('Error al cargar el archivo');
        } else {
            res.writeHead(200, { 'Content-Type': contentType });
            res.end(content);
        }
    });
};
```

**4. Crear el servidor y manejo de rutas:**
Se crea el servidor y variables para almacenar la ruta de los archivos y el tipo de contenido de este.
Si el recurso esta en los archivos, se servirá el recurso solicitado y este no está en los archivos, se servirá una página de error.
```
const server = http.createServer((req, res) => {
    console.log(`Solicitud recibida para: ${req.url}`);

    let filePath = ''; 
    let contentType = ''; 

    if (req.url === '/') {

        filePath = path.join(__dirname, 'index.html');
        contentType = 'text/html';
    
    } else if (req.url === '/BillieEilish') {
    
        filePath = path.join(__dirname, 'producto1.html');
        contentType = 'text/html';
    
    } else if (req.url === '/KendrickLamar') {
    
        filePath = path.join(__dirname, 'producto2.html');
        contentType = 'text/html';
    
    } else if (req.url === '/TheWeeknd') {
    
        filePath = path.join(__dirname,  'producto3.html');
        contentType = 'text/html';

    } else if (req.url === '/Rihanna') {
    
        filePath = path.join(__dirname,  'producto4.html');
        contentType = 'text/html';
    
    } else if (req.url === '/css/styles.css') {
    
        filePath = path.join(__dirname,  'css', 'styles.css');
        contentType = 'text/css';

    
    } else if (req.url === '/imagenes/producto1.jpg') {
    
        filePath = path.join(__dirname,  'imagenes', 'producto1.jpg');
        contentType = 'image/jpeg';
    
    } else if (req.url === '/imagenes/producto2.jpg') {
    
        filePath = path.join(__dirname,  'imagenes', 'producto2.jpg');
        contentType = 'image/jpeg';
    
    } else if (req.url === '/imagenes/producto3.jpg') {
    
        filePath = path.join(__dirname,  'imagenes', 'producto3.jpg');
        contentType = 'image/jpeg';
    
    } else if (req.url === '/imagenes/producto4.jpg') {
    
        filePath = path.join(__dirname,  'imagenes', 'producto4.jpg');
        contentType = 'image/jpeg';
    

    } else if (req.url === '/imagenes/favicon.png') {
    
        filePath = path.join(__dirname,  'imagenes', 'favicon.png');
        contentType = 'image/png';
    
    }
    else {
    
        // Si el recurso no se encuentra, servir una página de error
        filePath = path.join(__dirname, 'pag_error.html');
        contentType = 'text/html';
    
    }
```
**5. Iniciar el servidor:**
```
server.listen(PORT, () => {
    console.log(`Servidor escuchando en http://localhost:${PORT}`);
});
```


## Front-end

![](https://github.com/lmorenof2021/LTAW-Practicas/blob/main/P1/wiki.jpg)

La tienda se ha creado en HTML y el estilo en css (dentro de la carpeta css).
La página principal está hecha en index.html, la página de cada producto recibe el nombre de producto1.html, producto2.html, producto3.html y producto4.html; y la página de error se encuentra en pag_error.html.
Todas las imágenes se encuentran dentro de la carpeta imagenes.
Todas las páginas HTML se han hecho con el mismo css, styles.css.

# MANUAL DE USUARIO
Para poder acceder a mi tienda online, teiene que seguir los siguientes pasos:
1. Tener instalado node.js 
2. En el terminal, depués de haber descargado todas las carpetas y archivos necesarios de la carpeta P1, tiene que ejecutar el comanto :
```
node tienda.js
```
3. En el navegador tendra que escribir: http://127.0.0.1:8001/
4. Ahora ya podrá ver la tienda online. Le aparecerán los 4 artículos disponibles, donde en cada uno de ellos podrá pulsar el botón de "Ver más" para acceder a otra página en la que le aparecerá más información sobre ese producto.

# MEJORAS
Se han hecho las siguientes mejoras:
1. Se ha hecho un css detallado con mejoras como el movimiento de las letras del nombre de la tienda y de la página de error. Además de la transición al pasar el ratón por encima del producto.


