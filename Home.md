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

`home.html`
```html
<html>
<head>
	<title>Docuemnt</title>
</head>
<body>
	<h1>Hola mundo desde Swig</h1>
</body>
</html>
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
server.use(express.static(__dirname + '/public'));
```

Agregarmos un archivo css y lo unimos a home.html

```
Library 
├─public
│ └─css
│    main.css 
```

`main.css`
```css
body {
	background-color: #3c3c3c;
}
```

`home.html`
```html
<head>
  ...
  <link rel="stylesheet" type="text/css" href="/css/main.css">
</head>
```


### Más aplicaciones y rutas

[Ubicacion de archivos](https://github.com/JulioGrados/proyecto-libreria)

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

`apps/main/controllers.js`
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
var router_main = require('../apps/main/controllers.js');
var router_user = require('../apps/user/controllers.js');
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

`apps/user/controllers.js`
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

`apps/book/controllers.js`
```javascript
'use strict';
var express = require('express');
var router = express.Router();
router.route('/libro/:book_slug/')
	.get(function(req,res){
		res.render('book/book_detail.html');
	});
module.exports = router;
```

## MongoDB

###	Body Parser

Cambiar contraseña a tipo password, method=POST y boton de tipo submit


`views/user/register.html`
```html
<form method="POST">
	...
  	<input type="password" placeholder="Ingresa una contraseña" name="password">
	<button type="submit" class="login__registro__datos__boton">Registrar</button>
</form>	
```

Agregamos el metodo post al controlador del registro

`apps/user/controllers.js`
```javascript
router.route('/registrar/')
	.get(function(req,res){
		res.render('user/register.html');
	})
	.post(function(req,res){
		console.log(req.body);
	});
```

La informacion no puede ser interpretada por eso instalamos body parser

```
npm install body-parser --save
```

Integramos body-parser en server.js

`server.js`
```javascript
var bodyParser = require('body-parser');

server.use(bodyParser.urlencoded({ extended: false}));
```

###	MongoDB

[Documentacion e instalacion](https://docs.mongodb.com/manual/administration/install-community/)

Comandos basicos en la consola de mongo

Ver las bases de datos

```
show dbs
```

Usar una base de datos

```
use Libreria
```

Eliminar base de datos

```
db.dropDatabase()
```

###	Mongoose

Instalar mongoose

```
npm install mongoose --save
```

Para ordenar crearmos la carpeta config

```
Library
├─config
│  └─mongoose
│      index.js
```

Integrar mongoose al proyecto

`config/mongoose/index.js`
```javascript
'user strict';
var mongoose = require('mongoose');
mongoose.connect('mongodb://localhost/library')
module.exports = mongoose;
```

###	Esquemas y Modelos

Esquema -> Estructura
Modelo -> Intermediario

Creamos un archivo schemas.js en la aplicacion user

```
├─apps
│ ├─user
│ │  controllers.js
│ │  schemas.js
```

Aqui importamos mongoose para crear un esquema de usuario

`apps/user/schemas.js`
```javascript
'use strict'
var mongoose = require('../../config/mongoose');
var Schema = mongoose.Schema;
var schemas = {
	userSchema : new Schema({
		username : { type: String, require : true},
		password : { type: String }
	})
}
```

Creamos un archivo models.js en la aplicacion user

```
├─apps
│ ├─user
│ │  controllers.js
│ │  schemas.js
│ │  models.js
```

Aqui importamos mongoose y el esquema creado para crear un modelo del usuario

`apps/user/models.js`
```javascript
'use strict'
var mongoose = require('../../config/mongoose');
var userSchema = require('./schemas').userSchema;
var models = {
	User : mongoose.model('user',userSchema)
};
module.exports = models;
```

En el controlador importamos el modelo creado

```javascript
var User = require('./models').User;
```

Llenamos el modelo con la informacion obtenida del navegador

```javascript
.post(function(req,res){
		var user = new User({
			username : req.body.username,
			password : req.body.password
		})
		...
	});
```

Y lo guardamos en la base de datos

```javascript
.post(function(req,res){
		...
		user.save(function(err){
			if (err) {
				console.log(err);	
			}else{
				res.redirect('/ingresar/');
			}			
		})
		...
	});
```

Comprobar que la collecion ha sido creada en mongo

```
show dbs
```

```
use library
```

```
show collections
```

```
db.users.findOne()
```

###	Passport, Session y Cookies

Instalar passport

```
npm install passport --save
```

Crear archivo de configuracion

```
├─config
│  └─passport
│      index.js
```

Codigo de configuracion de passport

`config/passport/index.js`
```javascript
'use strict'
var passport = require('passport');
var passportConfig = function (server) {
	server.use(passport.initialize());
	server.use(passport.session());
	passport.serializeUser(function(user,done){
		done(null,user);
	});
	passport.deserializeUser(function(user,done){
		done(null,user);
	});	
};
module.exports = passportConfig;
```

Integracion en server.js

`server.js`
```javascript
require('./config/passport')(server);
```

Instalar cookie-parse

```
npm install cookie-parser --save
```

Integracion de cookie-parse

`server.js`
```javascript
var cookieParser = require('cookie-parser');
...
server.use(cookieParser());
```

Instalar express-sesion

```
npm install express-session --save
```

Integracion de express-session

`server.js`
```javascript
var session  = require('express-session');
...
server.use(session({
	secret: 'keyborad cat',
	resave: false,
	saveUninitialized: true	
}));
```

Instalar estrategia para logueo local

```
npm install passport-local --save
```

Archivo para configuracion de loguin local 

```
├─config
│  └─passport
│      index.js
│	   local.js	
```

Creamos las configuraciones de la autentificacion local

`config/passport/local.js`
```javascript
'use strict'
var passport = require('passport');
var LocalStrategy = require('passport-local').Strategy;

var local = function (server) {
	passport.use(new LocalStrategy({
			usernameField : 'username',
			passwordField : 'password',	
		},
		function (username,password,done) {
			console.log(username);
			console.log(password);
		}
	));

	server.post('/login',passport.authenticate('local', {
		successRedirect : '/',
		failureRedirect : '/ingresar/',
		failureFlash : true,
	}))
};

module.exports = local;
```

Agregar configuracion local en la general de passport

`config/passport/index.js`
```javascript
...
require('./local')(server);
```

Autentificacion de usuario y contraseña

Si la autenticacion es correcta dirige a home,
si no es correcta redirige a ingresar.

`config/passport/local.js`
```javascript
var User = require('../../apps/user/models').User;
...
function (username,password,done) {
	User.findOne({ username : username}).exec()
	.then(function (user){
		if (!user) {
			return done(null, false);
		}else {
			if(user.password == password) {
				return done(null, user);
			};
		}
	})
}
```

Para confirmar autentificacion del usuario en el main

`apps/main/controllers.js`
```javascript
console.log(req.user);
```

Instalar connec-flash para mensajes de errores

```
npm install connect-flash --save
```

Integremos connect-flash en el servidor

`server.js`
```javascript
var flash = require('connect-flash');
...
server.use(flash());
```

Enviamos mensaje de error si el usuario no esta registrado

`config/passport/local.js`
```javascript
if (!user) {
	return done(null, false, {'message' : 'El usuario '+ username + ' no esta registrado!'});
}
```

Servimos el mesaje de error al template de la vista mediante un contexto.

`apps/user/controllers.js`
```javascript
router.route('/ingresar/')
	.get(function(req,res){
		var context = {
			error_message: req.flash('error')[0]
		}
		res.render('user/login.html', context);
	});
```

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
│ │  schemas.js
│ │  models.js
│ └─book
│    controllers.js
├─config
│  └─mongoose
│      index.js		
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