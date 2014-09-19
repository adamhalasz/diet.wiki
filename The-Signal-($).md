With the default node.js you would have the `request` and `response` arguments in your callback when using `http.createServer()`. 

Diet combines these two objects into a single one then adds and fixes some commonly used methods in a more meaningful way for everyday use.

The signal (`$`) of each route can also be extended with `Plugins`. Plugins work together seamlessly in diet because the signal (`$`) object allows to pass data between plugins while keeping plugin namespaces in the signal (`$`) object. When multiple plugins are assigned to a route they form a `plugin chain`. The plugin chain is the key to write much less code and still achieve complex tasks. 

The handy signal object can be accessed in all the  `Routes` and `Plugins` as the first argument as you can see on the examples.



## **Example**
```js
var server = require('diet')

app = new server()
app.domain('http://localhost:8000/')
app.plugin('yo')
app.start()   

app.get('/ ', yo, function($){  // <-- `$` the dollar sign is the signal object
    $.end($.yo.sender + ' says ' + $.yo.message) // -> John says Yo!
})
```

## **Signal Methods**
This is a list of methods that you can access and use

| Method | Type | Description |
| :------------ | :------------ | :------------  
| **$.url**     | Object        | JSON Parsed `request.url`
| **$.query**   | Object        | JSON Parsed querystring
| **$.params**  | Object        | URL params from dynamic page routes like `/user/:id`
| **$.data**    | Object       | used in `html templates` and `$.json()` responses
| **$.body**    | Object        | JSON Parsed POST body data
| **$.headers** | Object        | An object of all the headers.
| **$.header(get, set)**     | Function        | Get or Set Headers. The second argument is for SET, if left empty it's GET.
| **$.redirect(path, statusCode)**     | Function        | Redirect the request to a different path. `path` is requried, `statusCode` is optional.
| **$.end(message)**     | Function        | End the response with an optional `message` 
| **$.chain()**     | Function        | Create a plugin chain manually on the fly inside a route 
| **$.method**     | String        | The method of the request it's eiher GET or POST
| **$.multipart**     | Boolean        | Check if a POST request's enctype is is multipart or not. The value is a boolean: `true` or `false`. 
| **$.noRoute**     | Boolean        | Check if a request has a matching registered route from `app.get` or `app.post`. The value is a boolean: `true` or `false`.

#### **$.url** - *object*
JSON Parsed `request.url`
```js
$.url = { 
    protocol: 'http:',
    slashes: true,
    host: 'example.com',
    hostname: 'example.com',
    href: 'http://example.com/',
    pathname: '/',
    path: '/' }
```

#### **$.query** - *object*
JSON Parsed querystring
```js
// http://example.com/?query=value
$.query = { query: 'value' }
```

#### **$.params** - *object*
URL params from dynamic page routes like `/user/:id`
```js
// GET http://example.com/user/eddie
$.params = { id: 'eddie' }
```

#### **$.data** - *object*
an object used in html templates and `$.json()` responses
```js
$.data = {}
```

#### **$.body** - *object*
JSON Parsed POST body data
```js
// POST http://example.com/?message=hello
$.body = { message: 'hello' }
```

#### **$.headers** - *object*
An object of all headers.
```js
$.headers = { host: 'example.com',
  connection: 'keep-alive',
  accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8',
  'user-agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/36.0.1985.125 Safari/537.36',
  'accept-encoding': 'gzip,deflate,sdch',
  'accept-language': 'en-US,en;q=0.8,da;q=0.6,hu;q=0.4',
  cookie: 'id=999' }
```

#### **$.header(get, set)** - *function*
Get or Set Headers. The second argument is for SET, if left empty it's GET. 
```js
$.header('cookie')                    // GET `cookie` -> 'id=999'
$.header('content-type', 'text/html') // SET `content-type` to `text/html`
```

#### **$.redirect(path, statusCode)** - *function*
Redirect the request to a different path. `path` is requried, `statusCode` is optional.

**Redirect to a Path**
```js
$.redirect('/to/some/path')        // internal redirect 
$.redirect('http://google.com/')   // external redirect
```
**Redirect Home**
```js
// redirect to home
$.redirect('home')
```
```js
// is the same as
$.redirect('/')
```
**Redirect Back**
```js
// redirect back
$.redirect('back')
```
```js
// is the same as
$.redirect($.request.headers.referer)
```

#### **$.method** - *string*
A string that you can use to check the method of the request. It's either GET or POST.
```js
// GET http://example.com/
$.method // -> GET

// POST http://example.com/publish
$.method // -> POST
```

#### **$.end(message)** - *function*
A function that ends the response and send back data to the requesting device.
```js
app.get('/', function($){
    $.end('end response')
})
```

#### **$.chain()** - *function*
Creates a plugin chain manually on the fly inside a route. This is useuful when you would like a create shortcut plugin that runs several other ones.

##### **Methods**
| Method | Description |
| :------------ | :------------  
| **chain.plugin(pluginName, pluginPath)**         | Add a plugin to the chain
| **chain.load(readyCallback)**         | Load the plugins into the chain in one-by-one after each other. readyCallback runs when all the plugins are ready. 

```js
app.get('/', function($){
	var chain = new $.chain()
	chain.plugin('db', app.db)
	chain.plugin('session', app.session)
	chain.plugin('notifications', app.alerts)
	chain.load(function(){
		$.end())
	})
})
```

#### **$.multipart** - *boolean*
Check if a POST request's enctype is is multipart or not. The value is a boolean: `true` or `false`.

#### **$.noRoute** - *boolean*
Check if a request has a matching registered route from `app.get` or `app.post`. The value is a boolean: `true` or `false`.