## **Hello HTML!**
![Complete Hello World example with HTML Template][4]

Setup a new project in **/project/index.js**
```js
// Require Diet
var server = require('diet')

// Create an App
var app = new server()

// Set Domain
app.domain('http://localhost:8000/')

// Load the HTML Template Engine
app.plugin('diet-ect', { alias: 'html' })	

// Start the App
app.start()

// Listen on GET /
app.get('/', function($){
	$.data.page = 'home'
	$.html()
})
```
And write an HTML view in **/project/static/index.html**
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Hello World</title>
	</head>
	<body>
		<h1>Hello World on the <u>{{-this.page}}</u> page!</h1>
	</body>
</html>
```