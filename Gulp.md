CatalystWP uses [Gulp](https://gulpjs.com/) to speed up and improve our development workflow by automatically compiling and minifying our assets, checking for errors in our code, and enforcing coding standards.

# General setup & adding tasks

To keep our code as clean and modular as possible, each Gulp task (or set of related tasks) lives in its own file in the `./gulp/tasks` folder. Any file in `./gulp/tasks` automatically gets required by the loop in `./gulp/index.js`. Adding a new task is as simple as creating a new task file in `./gulp/tasks`.

# Main tasks: default / build / watch

Run `gulp` to start the `default` task, which will clear out any files in `./assets/build` and compile all assets as detailed in the list of tasks below. Gulp will also begin watching for changes to your styles, JavaScript, and PHP source files, and recompile whenever changes are detected. [Livereload](https://www.npmjs.com/package/gulp-livereload) is set up to listen for changes as well, and we recommend using the [Livereload Chrome extension](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei) to take advantage of this tool.

You can choose to watch specifically for changes to styles, scripts, or PHP with `gulp watch-styles`, `gulp watch-js`, or `gulp watch-php`.

The `build` task performs a one-time compilation of assets (no watching/livereloading) and minifies the CSS using [gulp-cssnano](https://www.npmjs.com/package/gulp-cssnano).

# Asset handling tasks

### Sprites
The `sprites` task uses [sprity](https://www.npmjs.com/package/sprity) to generate image sprites and the necessary CSS to use them. This is helpful if your project includes numerous smaller images; instead of making a separate HTTP request for each image, sprites allow you to load several images at once.

Any PNG or JPG files placed in `./assets/src/img/icons` will automatically be added to `./assets/build/img/sprite.png`, and styles for each sprite will be added via `./assets/src/sprite.css`. The task is set up to generate both 1x and 2x (retina) versions of the sprites and load the appropriate version using a media query, so be sure your original files are saved at 2x size.

**Troubleshooting note:** The sprites task may throw an error with certain versions of Node. If you encounter the error `PluggableError in plugin 'run-sequence(sprites)'`, try using Node v6.10.1. We recommend using [Node Version Manager](https://github.com/creationix/nvm) to easily switch between Node versions.

### Scripts
Our webpack tasks (`build-webpack` and `watch-webpack`) take care of bundling JavaScript files and loading Handlebars templates.

> See [webpack.config.js](https://github.com/bokkagroup/atom/blob/master/webpack.config.js) and the CatalystWP [JavaScript standards](#) for more information.

### Styles
Our `css` task is responsible for transforming our styles with PostCSS plugins, checking that our styles conform to the rules set forth in [.stylelintrc](https://github.com/bokkagroup/atom/blob/master/.stylelintrc), and creating CSS source maps to help with debugging.

> See the [gulp configuration file](https://github.com/bokkagroup/atom/blob/master/gulp/tasks/styles.js) and the CatalystWP [CSS tools & standards](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards) for more information.

### Fonts
The `copyfonts` task simply copies any font files (TTF, WOFF, WOFF2, EOF, or SVG) from `./assets/src/fonts` to `./assets/build/fonts`.

### Images
The `image` task uses [gulp-imagemin](https://github.com/sindresorhus/gulp-imagemin) to minify images in the `./assets/src/img` folder (excluding items in the `icons` folder, which are handled by the `sprites` task).

### PHP Linting
We use [gulp-phpcs](https://github.com/JustBlackBird/gulp-phpcs) and [phplint](https://www.npmjs.com/package/phplint) to ensure our PHP code adheres to the [PSR-2](https://www.php-fig.org/psr/psr-2/) coding style guide and is free of validation errors. In order to use [gulp-phpcs](https://github.com/JustBlackBird/gulp-phpcs), you'll need to [install PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer#installation).
