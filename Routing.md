Routing is the method that we describe when we pre-register a response to an anticipated incoming request from a client like a web browser, mobile or desktop app. In other words Routing is the way to prepare your app for the battle.

In this section I'm going to discuss the 2 supported `http methods`,  `get` and `post` and show examples of `simple routing` and `dynamic` routing using the `path` argument.

## **Simple Routing**
Diet supports the `get` and `post`  routing methods.
```js
app.get('/', ...)            
// curl http://example.com/

app.get('/about', ...)       
// curl  http://example.com/about

app.get('/article/:id', ...)    
// curl http://example.com/articles/89934

app.post('/profile', ...)     
// curl -X POST http://example.com/profile
```

## **Dynamic Routing**
Diet supports Sinatra like dynamic routing. Everything in the route path after `:` is passed to `$.params` with the name you provided.

### **Get user by id**
As you can see `:id` becomes `$.params.id` which holds the value from the URL.
```js
app.get('/user/:id', function($){
    $.end('User is ' + $.params.id) 
})
// http://example.com/user/adam
// -> User is adam
```

### **Get calendar by date**
You can have **multiple params** in a route, each is assigned to the `$.params` object with the parameter name you provide.
```js
// Calendar Date
app.get('/calendar/:month/:day/:year', function($){
    var message = $.params.month ',' + $.params.day + ',' + $.params.year
    $.end(message)
})
// http://example.com/calendar/05/10/2014
// -> 05,10,2014
```

### **Get a list with a view option**
If you add `?` after the param such as `:view?` it becomes optional.
```js
app.get('/list/:view?', function($){
    if($.params.view == 'gallery'){
        $.end('Display #Gallery View') 
    } else {
        $.end('Display #List View')
    }
    
})
// http://example.com/list
// -> Display #List View

// http://example.com/list/gallery
// -> Display #Gallery View
```

## **When to use GET or POST?**

#### **The GET Method**
HTTP GET promotes URI addressability so, designers should adopt it for safe operations such as simple queries. 

- GET requests can be cached
- GET requests remain in the browser history
- GET requests can be bookmarked
- GET requests should never be used when dealing with sensitive data
- GET requests have length restrictions
- GET requests should be used only to retrieve data

#### **The POST Method**
POST is appropriate for other types of applications where a user request has the potential to change the state of the resource (or of related resources).

- POST requests are never cached
- POST requests do not remain in the browser history
- POST requests cannot be bookmarked
- POST requests have no restrictions on data length