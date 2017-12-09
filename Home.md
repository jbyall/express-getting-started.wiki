## Package Summary & Installation
Note: Use for reference only. See setup process below
+ Node.js
    + Summary: Server-side runtime environment (cross-platform), uses server-side javascript
    + Install: Get installer at nodejs.org
    + Version Used: 8.9.3
+ Express
    + Summary: Web development framework that handles things like routing, view rendering, etc
    + Version Used: ^4.16.2
+ Handlebars
+ Gulp
+ Bower

## Setup Process
1. Check for node.js and install if needed
    + Run from command line: `node -v`
    + If don't see v8.9.3 or greater, install or upgrade (see above)
2. Create app.js file
3. Initialize application with `npm init`
    + NOTE: make sure cd to directory containing app.js file
    + Will be prompted for options, can accept all defaults
    + This will create packages.json file
4. Install express with `npm install express --save`
    + Will see express in packages.json dependencies
5. Update app.js:
```
// Gives reference to express
var express = require('express');
// Create instance of express
var app = express();

// Handle root get request
app.get('/', function(req, res){
    res.send('hello world');
});

// Tells app to listen on a port
var port = 5000;
app.listen(port, function(err){
    console.log('listening on port ' + port);
});
```
6. Update packages.json to enable npm start:
```
"scripts": {
    ...
    "start": "node app.js"
  },
```
7. Start app with `npm start` then navigate to the port in web browser
