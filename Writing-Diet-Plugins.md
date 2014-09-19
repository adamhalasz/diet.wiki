# **Writing Diet Plugins**
Writing diet plugins are almost identical to writing node.js modules except plugins have a different require method and are directly connected to Routes.

To effectively demonstrate this we'll create a very simple bank application. The bank will have a `name` and a `vault`. We'll fill the vault with `6 money` when the application starts.


#### **1) Part 1: Require Plugins:**
You can register plugins with `app.plugin()`. Plugins are only initialized after `app.start()` was executed. 
```js
// cd ~/yourProject
var server = require('diet')
var app = new server()
app.domain('http://localhost:8000/')

// require the bank plugin from the node_modules folder
app.plugin('bank', { name: 'John Doe', vault: 6 })

// start the application
app.start()
```

#### **2) Part 2: Accessing custom options from the source code of the plugin:**
```js
// cd ~/yourProject/node_modules/bank
var options = module.parent.options;

// let's see how much money the bank has
// prints -> The "John Doe Bank" has $6
console.log(' # The "'+ options.name +' Bank"'
		    + ' has $'+ options.vault ) 
    

// then we need to return the plugin
module.parent.return() 
```

#### **3) Part 3: Create a Global Plugin for all routes:**
Everyone who visits the app will be able to see and change the value of the vault with the `deposit` and `withdraw` methods.

Let's extend our bank plugin with a `global` function inside `exports.onload`:
```js
// cd ~/yourProject/node_modules/bank
// Note: `module.parent.app` and `module.parent.options` are stored in memory
var options = module.parent.options;

exports.global = function($){
	// this creates a new instance 
	// of the $.bank in visitors route
	this.name = options.name
	this.vault = options.vault
	this.deposit = function(amount){
		options.vault += parseInt(amount)
	}
	this.withdraw = function(amount){
		options.vault -= parseInt(amount)
	}
	$.return(this)
}

module.parent.return()
```
Now that we created the plugin we can access the `$.bank` in all Routes of the `app`. Let's extend our *index.js* file with some `Routes` so visitors can `see` the vault and `withdraw`/ `deposit` virtual money.
```js
// cd ~/yourProject/index.js
var server = require('diet')
var app = new server()

// setup domain
app.domain('http://localhost:8000/')

// use the bank plugin
app.plugin('bank', { name: 'John Doe', vault: 6 })

// start the application
app.start()

// instruct our app to
// print 'The "Y Bank" owns $X'
// upon visiting /
app.get('/', function($){
	$.end('The "'+ $.bank.name +' Bank" ' + 'has $'+ $.bank.vault)
})

// instruct our app to
// deposit X amount of money into the vault 
// upon visiting /banks/deposit/10 
app.get('/bank/deposit/:amount', function($){
	$.bank.deposit($.params.amount)
	$.redirect('home')
})

// instruct our app to
// withdraw X amount of money from the vault
// upon visiting /banks/withdraw/5  
app.get('/bank/withdraw/:amount', function($){
	$.bank.withdraw($.params.amount)
	$.redirect('home')
})
```
And we're done! Navigate to your project's folder in your terminal and run the application:
```bash
# bash screen 1
cd ~/yourProject/
node index.js
```

Now open another terminal screen and let's test the app:
```bash
# bash screen 2
curl "http://localhost:8000/"
// The "John Doe Bank" has $6

curl -L "http://localhost:8000/bank/deposit/8"
// The "John Doe Bank" has $14

curl -L "http://localhost:8000/bank/widthraw/4"
// The "John Doe Bank" has $10

```
Sweet! I admit it's a pretty retarded bank app, but hey I hope at least you've got some of the ideas behind the `global plugins`.

#### **3) Part 4: Create a Local Plugin:**

Local plugins are only used in specified routes. Let's create a `currency converter` plugin that we'll use in the  `/convert/:currency` route.

The converter plugin will use `$.bank.vault` from the `bank` plugin. We can do this because global plugins always load first, before the local plugins.

```js
// cd ~/yourProject/node_modules/convert
exports.local = function($){
	// The bank's balance is in USD
	// I'll use today's (September 19, 2014)
	// exchange rate 
	if($.params.currency == 'EUR'){
		this.amount = $.bank.vault * 0.77;
		this.symbol = '€';
		
	} else if ($.params.currency == 'GBP'){
		this.amount = $.bank.vault * 0.60;
		this.symbol = '£'
	}
	$.return(this)
}

module.parent.return()

```
Now let's add the `convert` plugin and the route `/convert/:currency` to *index.js*
```js
// use the convert plugin with a reference
var convert = app.plugin('convert')

// instruct our app to
// print 'The "Y Bank" owns X(symbol) Z.'
// upon visiting /
app.get('/convert/:currency', convert, function($){
	$.end('The "'+ $.bank.name +' Bank" '
	    + 'has '+ $.convert.symbol + $.convert.amount)
})
```

Voila! Let's test this. First run the app:
```bash
# bash screen 1
cd ~/yourProject/
node index.js
```

Then test the new Plugin & Route:
```bash
# bash screen 2
curl "http://localhost:8000/convert/EUR"
// The "John Doe Bank" has €7.7

curl "http://localhost:8000/convert/GBP"
// The "John Doe Bank" has £6

```