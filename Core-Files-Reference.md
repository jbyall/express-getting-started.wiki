## app.js
```
// Gives reference to express
var express = require('express');
// Create instance of express
var app = express();

// Static File Middleware
app.use(express.static('public'));
// Set view templates directory
app.set('views', './src/views');
// Set view engine to Handlebars
var handlebars = require('express-handlebars');
app.engine('.hbs', handlebars({extname: '.hbs'}));
app.set('view engine', '.hbs');

// Handle root get request
app.get('/', function(req, res){
    // Return view with data
    res.render('index', {title: 'Hello Bond', myArray: ['apples','bananas']});
});

// Tells app to listen on a port
var port = process.env.PORT || 5000;
app.listen(port, function(err){
    console.log('listening on port ' + port);
});
```

## packages.json
```
{
  "name": "express-getting-started",
  "version": "1.0.0",
  "description": "App created while learning expressjs",
  "main": "app.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node app.js"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/jbyall/express-getting-started.git"
  },
  "author": "",
  "license": "ISC",
  "bugs": {
    "url": "https://github.com/jbyall/express-getting-started/issues"
  },
  "homepage": "https://github.com/jbyall/express-getting-started#readme",
  "dependencies": {
    "express": "^4.16.2",
    "express-handlebars": "^3.0.0"
  }
}
```

## gulpfile.js
**NOTE - See pluralsight course before using gulp**
**NOTE - Will need optional dependencies installed (see Gulp summary in wiki home page)**
```
var gulp = require('gulp);
var jshint = require('gulp-jshint');
var jsFiles = ['*.js','src/**/*.js'];

// run from cmd with >gulp style
// configure rules in .jscsrc and .jshintrc
gulp.task('style', function(){
    gulp.src(jsFiles)
        .pipe(jshint())
        .pipe(jshint.reporter('jshint-stylish', {
            verbose: true
        }))
        .pipe(jscs());
});

// inject js and css references into html
// NOTE - requires bower and wiredep
gulp.task('inject', function(){
    var wiredep = require('wiredep').stream;
    var inject = require('gulp-inject');
    var injectSrc = glup.src(['./public/css/*.css','./public/js.*.js'], {read: false});
    var injectOptions = {
        ignorePath: '/public'
    };
    var options = {
        bowerJson: require('./bower.json'),
        directory: './public/lib',
        ignorePath: '../../public'
    }

    return gulp.src('./src/views/*.html')
        .pipe(wiredep(options))
        .pipe(inject(injectSrc, injectOptions))
        .pipe(gulp.dest('.src/views'));
});
```