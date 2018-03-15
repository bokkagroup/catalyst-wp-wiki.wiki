In the interest of keeping our CSS maintainable and consistent, the [Atom](#) theme includes the Gulp task runner to support modern tooling, and is built with the following best practices in mind. Additionally the entire Catalyst WP toolbox follows Atomic Design principles, which you can read more about [here](#). 

In general, we should aim to write CSS that's efficient, readable, and easy for any developer to update without the fear of breaking other parts of the site. Ideally, our linting will enforce as many of these standards as possible, but some are more qualitative and require critical thinking as you're writing your code.

### Contents
* [Tools](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#tools)
    * [Gulp task](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#gulp-task)
    * [PostCSS](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#postcss)
* [Standards](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#standards)
    * [File structure](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#file-structure)
    * [Best practices](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#best-practices)

# Tools

**Included Features:**

* [Normalize.css](https://necolas.github.io/normalize.css/) Reset browser inconsistencies and start with sensible defaults
* [`box-sizing: border-box`](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)

### Gulp task

The Atom theme includes a Gulp `css` task for linting, processing, and compiling our stylesheets, along with generating sprites and copying font files, among other things. You can read more about the Gulp setup and individual tasks [here](#). 

## PostCSS

PostCSS is used for transforming our source styles via plugins. With these plugins we can use features such as variables, mixins, nested rules, imports, and more. If you've ever used Sass or Less it should be familiar to you.

**Included plugins:**

* [Autoprefixer](https://github.com/postcss/autoprefixer)
* [Lost Grid](http://lostgrid.org/)
* [stylelint](https://github.com/stylelint/stylelint)
* [Font Magician](https://github.com/jonathantneal/postcss-font-magician)
* Plus support for imports, mixins, nested properties, and more

> Check out the [gulp configuration file](https://github.com/bokkagroup/atom/blob/master/gulp/tasks/styles.js) for details

### Linting

Atom utilizes the [stylelint](https://www.npmjs.com/package/stylelint) package for linting and reporting, implemented as a postcss plugin inside of the Gulp styles task. 

**Note:** For configuration options see the `.stylelintrc` file located in the root of the Atom theme. 

## Mixins

Explain responsive mixins, other useful functions for columns, etc.

# Standards

## File Structure

Pre-processed CSS is located at `/src/css`. Within that directory you will find the following folder and file structure, which follows the Atomic design principles you will see throughout the theme. 

```
atoms/
|- buttons.css
|- text.css
   ...
base/
|- forms.css
|- global.css
|- mixins.css
|- variables.css
   ...
molecules/
|- photo-gallery.css
|- slide.css
   ...
organisms/
|- accordion.css
|- basic-content-block.css
|- brand-window.css
   ...
vendor/
|- jquery.fancybox.css
   ...
admin.css    # Styles for the WordPress admin interface
main.css     # Entry point for all CSS, should contain only @import statements
```

## Best Practices

[media queries and breakpoints]

[examples]