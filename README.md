# gulp-table2csv

gulp-table2csv is a [gulp](https://github.com/wearefractal/gulp) plugin to convert html table to csv easily.

## Recap (2014–2018)

Version 1.0.0 (tag `v1.0.0`) came out on 19/02/2014: the plugin reads each HTML file with `jsdom` and jQuery, turns
the rows of `table tr` into CSV lines and renames the output file the same way `gulp-rename` does (string, function or
hash). The only later change, on 05/02/2018, moved jQuery from `~2.1.0` to `^3.3.1` and added `package-lock.json`.
**Status:** inactive, no commits since 05/02/2018. History in [CHANGELOG.md](CHANGELOG.md).

## Usage

gulp-table2csv provides simple file converting methods.

```javascript
var table2csv = require("gulp-table2csv");

// convert via function
gulp.task('html2csv', function() {
	return gulp.src('./html/*.html')
	    .pipe(table2csv(function (path) {
	        path.dirname += "/csv";
	        path.extname = ".csv"
	    }))
	    .pipe(gulp.dest("./"));
});


// convert via hash
gulp.task('html2csv', function() {
	return gulp.src("./src/main/text/yo.html", { base: process.cwd() })
	    .pipe(table2csv({
			dirname: "main/text/ciao",
			basename: "aloha",
			prefix: "bonjour-",
			suffix: "-hola",
			extname: ".csv"
	    }))
	    .pipe(gulp.dest("./"));
});
```


## Notes

* `dirname` is the relative path from the base directory set by `gulp.src` to the filename.
  * `gulp.src()` uses glob-stream which sets the base to the parent of the first directory glob (`*`, `**`, [], or extglob). `dirname` is the remaining directories or `./` if none. glob-stream versions >= 3.1.0 (used by gulp >= 3.2.2) accept a `base` option, which can be used to explicitly set the base.
  * `gulp.dest()` renames the directories between `process.cwd()` and `dirname` (i.e. the base relative to CWD). Use `dirname` to rename the directories matched by the glob or descendents of the base of option.
  * KNOWN ISSUE: The base set when using brace expansion may not be what you expect (See wearefractal/glob2base#1). Use the `base` option described above.
* `basename` is the filename without the extension like path.basename(filename, path.extname(filename)).
* `extname` is the file extension including the '.' like path.extname(filename).
* The first row of each table is read from its `th` cells and every other row from its `td` cells; each cell becomes a
  quoted CSV field, with inner double quotes doubled.

## Development

```bash
npm install
npx gulp jshint   # lint index.js with the rules in .jshintrc
```

## License

[MIT License](http://en.wikipedia.org/wiki/MIT_License)
