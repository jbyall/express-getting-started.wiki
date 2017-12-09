## app.js
```
```
## gulpfile.js
*NOTE - Will need optional dependencies installed (see Gulp summary in wiki home page)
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
    var options = {
        bowerJson: require('./bower.json'),
        directory: './public/lib',
    }

    return gulp.src('./src/views/*.html')
        .pipe(wiredep(options))
        .pipe(gulp.dest('.src/views'));
});
```
## packages.json
```
```