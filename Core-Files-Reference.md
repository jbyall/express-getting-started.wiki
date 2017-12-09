## app.js
```
```
## gulpfile.js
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