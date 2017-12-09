# Link to pluralsight course:
https://app.pluralsight.com/library/courses/nodejs-express-web-applications/table-of-contents
## Package Summary & Installation
Note: Use for reference only. See setup process below
+ Node.js > Server-side runtime environment (cross-platform), uses server-side javascript
    + Install: Get installer at nodejs.org
    + Version Used: 8.9.3
+ Express > Web development framework that handles things like routing, view rendering, etc
    + Install: `npm install express --save`
    + Version Used: ^4.16.2
+ Handlebars > View template engine
    + Install: `npm install express-handlebars --save`
    + Note: View engine set in middleware (see Core Files Reference > app.js)
+ Gulp > Task manager, runs scripts for us automatically
    + Install globally: `npm install -g gulp`
    + Install dev dept: `npm install gulp --save-dev` (will see in packages.json devDependencies, only used locally)
    + Install optional: `npm install --save-dev gulp-jshint gulp-jscs jshint-stylish`
    + Used for in this project:
        + Running JSHint & JSCS scripts
        + Used with bower and wiredep to install js and css dependencies into html
+ Bower
    + Package manager for front-end (web) packages
+ JSHint & JSCS 
    + JSHint > Enforces coding conventions and detects errors, .jshintrc file
    + JSCS > Enforces code styling, .jscsrc file
    + [Reference link for JSHint and JSCS](https://github.com/jonathanfmills/CodingStandards)
    + Code editor may have plugins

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
