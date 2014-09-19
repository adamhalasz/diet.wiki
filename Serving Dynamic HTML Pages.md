### Create a new Folder somewhere on your machine:
```bash
## create the folder
mkdir project

## navigate into the folder
cd project
```

### Install dependencies
I'm using `diet-ect` as the template engine:
```
npm install diet-ect
```

### index.js
Now create an `index.js` file in your project:
```js
// ~/project/index.js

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

### index.html
By default `diet-ect` serves files from the `yourProject/static` folder. Create the `/static` folder in your project and add also add an `index.html` file. *(/project/static/index.html)*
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

### Run your app
Open your terminal and run the app with node. Then open your browser and see the working site on `http://localhost:8000/`
```
node index.js
```

