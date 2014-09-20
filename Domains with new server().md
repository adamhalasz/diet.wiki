### **Single Domain:**
```js
var app = new server()
app.domain('http://yourDomain.com/') // <-- ! full url required
app.start()
```
### **Multiple Domains on the same and different Ports:**
In some cases you might want to serve multiple domains with the same node.js application. Diet handles this beautifully. 
```js
// Diet
var server = require('diet')

// Main Domain
var app = new server()
app.domain('http://example.com/')
app.start()
app.get('/', function($){
	$.end('hello world ')
})

// Sub Domain
var sub = new server()
sub.domain('http://subdomain.example.com/')
sub.start()
sub.get('/', function($){
	$.end('hello world at sub domain!')
})

// Other Domain
var other = new server()
other.domain('http://other.com/')
other.start()
other.get('/', function($){
	$.end('hello world at other domain')
})
```

## **Methods returned by `new server()`**

| Method | Description |
| :------------ | :------------  
| **app.plugin('plugin_name', config)**         | includes a plugin, config is an optional object
| **app.start(callback)**         | Starts the application by loading plugins and launchung the HTTP(S) Server. callback is optional
| **app.domain(url)**         | Specifiy the domain your server will listen to. `url` can be a URL string or Node.js URL Object
| **app.get(path, plugins...)**         | Register a GET Route
| **app.post(path, plugins...)**         | Register a POST Route
| **app.path**         | The system path to your application. It is `process.cwd()` by default
| **app.server**         | The returne value of `http.createServer` and `https.createServer`