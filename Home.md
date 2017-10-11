# Curso: Fundamentos de Node.js
* Web: devcode.la
* Link: https://devcode.la/cursos/fundamentos-nodejs
* Repositorio: https://github.com/DevCodela/CursoFundamentosNodeJS


## Introduccion a Express

### Event Loop, Event Emitter, Callbacks

Iniciar un proyecto en Node JS


```
npm init
```

Iniciar un servidor con http en archivo server.js

```
Library
  server.js
  package.json
```

[Documentacion de http](https://nodejs.org/api/http.html#http_class_http_server)
```javascript			
'use strict';
var http = require('http');
var server = http.createServer();
server.listen(8000);
```
Callback para peteciciones del navegador
```javascript	
server.on('request', function (req,res)  {
	console.log('Estoy haciendo una peticion');
});
```	
 Callback para el evento del servidor
```javascript
server.listen(8000, function(req,res) {
	console.log('El servidor esta corriendo en el puerto '+ 8000);
});
```	
Callback en la creacion de un servidor
```javascript
var server = http.createServer(function(req,res){
	console.log("Se esta haciendo una peticion");
});
```	
Correr el servidor en consola
```javascript
node server 
```	

### Variables de Entorno 

Variable de entorno de la consola al servidor
```javascript
var port = process.env.PORT || 8000; 
server.listen(port, function(req,res) {
	console.log('El servidor esta escuchando en el puerto '+ port);
}); 
```
consola
```		
PORT=3000 node server
```	

### Hola Mundo

```javascript
var server = http.createServer(function(req,res){
	res.writeHead(200, {'content_type': 'text/plain'});
	res.end("Hello World");
});
```

### Rutas en ExpressJS

Instalar express en el proyecto y registro en package.json
```
npm install express --save
```

Creacion de un servidor
```javascript
var express =  require('express'); 
var server = express();

```
Enviar informacion del servidor al cliente
```javascript
server.get('/',function(req,res){
	res.send('Hello World');
});
```
			 
### npm

Npm es un gestor de paquetes
[Documentación](https://www.npmjs.com/)

###	Common.js y MVC

* Common.js
	Filosofia para estandarizar modulos en nodeJS
* MVC
	Modelo vista controlador

###	Supervisor

Instalar la dependencia supervisor
```
npm install supervisor -g
```
Utizandolo en consola
```
supervisor server.js
```
Reinicia automaticamente el servidor cuando detecta cambios.

###	Estructurando el proyecto

```
Library
└─apps
│ └─main
│     controllers.js
├─routers
│   index.js 
└─node_modules
  server.js
  package.json
```

Utilizando router definimos la ruta del home

`apps/main/controllers.js`
```javascript			
'use strict';
var express = require('express');
var router = express.Router();
router.route('/')
	.get(function(req,res){
		res.send('Hello World');
	});
module.exports = router;
```

Archivor de coneccion del servidor a las rutas de cada aplicación

`routers/index.js`
```javascript			 	
'use strict';
var router_main = require('../apps/main/controllers.js');
var routers = function(server) {
	server.use('/', router_main)
};
module.exports = routers;
```
`server.js`
```javascript
require('./routers')(server);
```

###	Motor de Templates : Swig
```
Library
├─views
│ └─main
│	 home.html
```

Instalacíon
```
npm install swig --save
```
Integracion con express
```javascript
var swig = require('swig');
server.engine('html',swig.renderFile);
server.set('view engine', 'html');
server.set('views', __dirname + '/views');
swig.setDefaults({cache: false});
```
Cambiar send por render para un template
```javascript
router.route('/')
	.get(function(req,res){
		res.render('main/home.html')
	});
module.exports = router;
```

###	Archivos Estáticos
```
Library 
├─public
│ ├─img
│ ├─js
│ └─css
```

Direccionar la ruta de los archivos estaticos
```javascript
server.use(express.static(__dirname + './public'));
```

### Más aplicaciones y rutas

Agregar archivos del template
```
├─views
│ ├─main
│ │	 index.html
│ ├─user	
│ │	 login.html
│ │  register.html
│ └─book	
│	 book_detail.html
├─public
│ ├─img
│ │	 eloquent-js.png
│ │	 usuario.jpeg
│ │	 rails.png
│ │	 progit.jpg
│ │	 profesor.png
│ │	 probar.png
│ │	 comentario_vacio.png
│ │	 code-bright.jpg	
│ ├─fonts
│ │	 icomoon.eot
│ │	 icomoon.svg
│ │	 icomoon.ttf
│ │	 icomoon.woff	
│ └─css
│	 fonts.css
│    main.css
```
Cambiamos la pagina de inicio por index.html
`apps/main/controller.js`
```javascript
router.route('/')
	.get(function(req,res){
		res.render('main/index.html');
	});
module.exports = router;
```
Agregar modulo de usuarios en apps y añadir
```
├─apps
│ ├─main
│ │  controllers.js
│ ├─user
│ │  controllers.js
```

`routers/index.js`
```javascript			 	
var router_main = require('../apps/main/controllers.js')
var router_user = require('../apps/user/controllers.js')
var routers = function(server) {
	server.use('/', router_main);
	server.use('/', router_user);
};
module.exports = routers;
```
Controladores del modulo user
```
├─views
│ └─user	
│	 login.html
│    register.html
```

`apps/user/controller.js`
```javascript
'use strict';
var express = require('express');
var router = express.Router();
router.route('/ingresar/')
	.get(function(req,res){
		res.render('user/login.html');
	});
router.route('/registrar/')
	.get(function(req,res){
		res.render('user/register.html');
	});
module.exports = router;
```
Agregamos apliacion book
```
├─apps
│ ├─main
│ │  controllers.js
│ ├─user
│ │  controllers.js
│ └─book
│    controllers.js
```

`routers/index.js`
```javascript			 	
var router_main = require('../apps/main/controllers.js')
var router_user = require('../apps/user/controllers.js')
var router_book = require('../apps/book/controllers.js')
var routers = function(server) {
	server.use('/', router_main);
	server.use('/', router_user);
	server.use('/', router_book);
};
```

```
├─views
│ └─book	
│	 book_detail.html
```

Parametro en la url
`apps/book/controller.js`
```javascript
'use strict';
var express = require('express');
var router = express.Router();
router.route('/libro/:book_slug')
	.get(function(req,res){
		res.render('book/book_detail.html');
	});
module.exports = router;
```

## MongoDB

###	Body Parser
###	MongoDB
###	Mongoose
###	Esquemas y Modelos
###	Passport, Session y Cookies
###	Sesiones en Redis
###	Locals y Middlewares
###	Entornos de Desarrollo
###	MEDIA_URL y Modelos
###	Formidable
###	QuickThumb
###	Queries en Mongoose

```
Library
├─apps
│ ├─main
│ │  controllers.js
│ ├─user
│ │  controllers.js
│ └─book
│    controllers.js		
├─routers
│   index.js 
├─views
│ ├─main
│ │   index.html
│ ├─user	
│ │	 login.html
│ │  register.html
│ └─book	
│	 book_detail.html
├─public
│ ├─img
│ │	 eloquent-js.png
│ │	 usuario.jpeg
│ │	 rails.png
│ │	 progit.jpg
│ │	 profesor.png
│ │	 probar.png
│ │	 comentario_vacio.png
│ │	 code-bright.jpg	
│ ├─fonts
│ │	 icomoon.eot
│ │	 icomoon.svg
│ │	 icomoon.ttf
│ │	 icomoon.woff	
│ └─css
│	 fonts.css
│    main.css
└─node_modules
  server.js
  package.json
```