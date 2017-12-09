## app.js
```
```
## gulpfile.js
*NOTE - Will need optional dependencies installed (see Gulp summary in wiki home page)
```
var gulp = require('gulp);
var jshint = require('gulp-jshint');
var jsFiles = ['*.js','src/**/*.js'];

gulp.task('style', function(){
    gulp.src(jsFiles)
        .pipe(jshint());
});
```
## packages.json
```
```