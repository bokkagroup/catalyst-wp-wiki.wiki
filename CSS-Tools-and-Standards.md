In the interest of keeping our CSS maintainable and consistent, the [Atom](#) theme includes the [Gulp](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/Gulp) task runner to support modern tooling, and is built with the following best practices in mind. Additionally the entire Catalyst WP toolbox follows Atomic Design principles, which you can read more about [here](#). 

In general, we should aim to write CSS that's efficient, readable, and easy for any developer to update without the fear of breaking other parts of the site. Ideally, our linting will enforce as many of these standards as possible, but some are more qualitative and require critical thinking as you're writing your code.

### Contents
* [Tools](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#tools)
    * [PostCSS](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#postcss)
    * [Mixins](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#mixins)
* [Standards](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#standards)
    * [File structure](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#file-structure)
    * [Best practices](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#best-practices)

# Tools

### Gulp

The Atom theme includes a Gulp `css` task for linting, processing, and compiling our stylesheets, along with generating sprites and copying font files, among other things. You can read more about the Gulp setup and individual tasks [here](#). 

**Included Features:**

* [Normalize.css](https://necolas.github.io/normalize.css/) Reset browser inconsistencies and start with sensible defaults
* [`box-sizing: border-box`](https://www.paulirish.com/2012/box-sizing-border-box-ftw/)

## PostCSS

[PostCSS](https://github.com/postcss/postcss) is used for transforming our source styles via plugins. With these plugins we can use features such as variables, mixins, nested rules, imports, and more. If you've ever used Sass or Less it should be familiar to you.

**Included plugins:**

* [Autoprefixer](https://github.com/postcss/autoprefixer)
* [Lost Grid](http://lostgrid.org/)
* [stylelint](https://github.com/stylelint/stylelint)
* [Font Magician](https://github.com/jonathantneal/postcss-font-magician)
* Plus support for imports, mixins, nested properties, and more

> See the [gulp configuration file](https://github.com/bokkagroup/atom/blob/master/gulp/tasks/styles.js) for details

### Lost Grid

Lost Grid, as you might have guessed, is a twelve column grid system built on top of PostCSS allowing you to easily start creating layouts. 

> See the [official docs](http://lostgrid.org/docs.html) for more information. 

### Linting

Atom utilizes the [stylelint](https://www.npmjs.com/package/stylelint) package for linting and reporting, implemented as a postcss plugin inside of the Gulp styles task. 

> For configuration options see the `.stylelintrc` file located in the root of the Atom theme. 

## Mixins

A variety of mixins are provided to help with creating columns and layouts, media queries, and more. The most useful of these are the breakpoint mixins for creating mobile-first, responsive styles. 

The 3 main, default breakpoints are: 
* 740px, `tablet`
* 960px, `desktop`
* 1160px, `desktop-large`

To use this mixin within your CSS, simply pass the variable name to the `@mixin` function:

```
.text {
    padding: 0 3rem;

    @mixin tablet {
        padding: 0 4.5rem;
    }
}
```

### Mobile-first media queries

As mentioned above all responsive breakpoints take a mobile-first approach by using `min-width`. This means we start with mobile styles, and as the screen gets bigger we add new styles to accommodate. See our [best practices](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/CSS-Tools-and-Standards#add-dont-subtract) below for more information.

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

While not strictly enforced, following the best practices outlined below will help you write more organized and efficient CSS that's easier to maintain. 

### General

* **Put a blank line between rules** and **alphabetize all declarations** for consistency.
* **Use lowercase and separate words with hyphens** when naming selectors. Avoid camelcase and underscores.
* When grouping selectors, put each on its own line.
    ```
    .like,
    .this {
        color: $green;
    }

    .not, .so-great {
        color: $green;
    }
    ```
* Don't use tag selectors to qualify classes.
    ```
    h1.do-not-do-this {
        font-size: 4rem;
    }

    .this-is-ok {
        font-size: 4rem;
    }
    ```
* **Don't apply `margin-bottom` to organisms by default.** This tends to cause issues down the line as we reuse organisms in different configurations. For example, while it work to have a bottom margin for a brand window on the homepage, we might want to use that same brand window on another page where it's followed by a different organism that has a colored background, and the bottom margin will result in an undesired gap.

### Nesting

* Ideally, **don't nest blocks of CSS longer than ~50 lines**. It gets confusing when it doesn't fit on one screen and you can't see the parent selector without scrolling. Sometimes it can't be avoided (especially when media queries are involved), but we should think about whether something really needs to be nested, or if there's a cleaner/less specific way to accomplish it.
* As a general rule, **don't nest beyond 4 levels deep**.
* Nest @media mixins directly under the element they affect whenever possible. This provides better context and makes it easier how the styles within the media query relate to the element's original styles.

    **Not so great:**
    ```
    .item {
        background: $gray;
        padding: 2rem;

        .title {
            border-bottom: 1px solid $gray;
            font-size: 2rem;
        }

        .body {
            margin: 2rem 0 0;
        }

        @mixin tablet {
            float: left;
            padding: 3rem;
            width: 25%;

            .title {
                font-size: 3rem;
            }
        }

        @mixin desktop {
            .title {
                font-size: 3.3rem;
            }
        }
    }
    ```
    **Better:**
    ```
    .item {
        background: $gray;
        padding: 2rem;

        @mixin tablet {
            float: left;
            padding: 3rem;
            width: 25%;
        }

        .title {
            border-bottom: 1px solid $gray;
            font-size: 2rem;

            @mixin tablet {
                font-size: 3rem;
            }

            @mixin desktop {
                font-size: 3.3rem;
            }
        }

        .body {
            margin: 2rem 0 0;
        }
    }
    ```

### Add, don't subtract

* In general, a good principle is **add, don't remove styles**. The default/base styles should be the simplest, and additional declarations affecting an element should add to the existing styles rather than undo/reset styles.

    **Not so great:**
    ```
    .item {
        padding: 30px;

        &.remove-padding {
            padding: 0;
        }
    }
    ```
    **Better:**
    ```
    .item { 
        &.has-padding {
            padding: 30px;
        }
    }
    ```

* This also applies to media queries — whenever it makes sense to do so (i.e. when the mobile version requires fewer rules), **structure CSS with mobile-first principles in mind**. Use min-width media queries to add/change styles as the viewport size increases, rather than removing styles as the viewport shrinks.

    **Not so great:**
    ```
    .item {
        background: #333;
        border: 1px solid #fff;
        float: left;
        height: 300px;
        width: 25%;

        @media (max-width: 767px) {
            border: 0 none;
            float: none;
            width: auto;
        }
    }
    ```
    **Better:**
    ```
    .item {
        background: #333;
        height: 300px;

        @media (min-width: 768px) {
            border: 1px solid #fff;
            float: left;
            width: 25%;
        }
    }
    ```

### Selectors and specificity
* When modifying an existing element for a specific use, try to use specific class names. For example, instead of `.button.blue` use `.button.button-blue`
* **Avoid overly specific selectors**, as they make it harder to reuse or override styles. As a general rule, selectors should be specific enough to prevent styles from affecting unintended elements, and no more specific than that.
* **Avoid repeating styles whenever possible**. In the following example, the two selectors have very similar styles, but are too specific to be reused, so several lines of CSS are repeated. A better solution would be to create a class (e.g. .button) that can be used more widely and modified for specific variations if needed.
* **Use classes, not IDs, for CSS selectors**.
* **Don't use `!important`** unless absolutely necessary.

### Typography
* **Font-size**: Use rem and/or em for font sizes whenever possible. Avoid using px for font-size. By setting `html: font-size: 62.5%;` and `body: font-size: 100%;` **1rem** will equal **10px** on default browser settings, enabling us to use rem for sizing without needing to do any special calculations.
* **Line-height**: In most cases, units should not be used, just a number. For example, use  `line-height: 1.4` instead of `line-height: 1.4em`. [Reference](http://tzi.fr/css/line-height-units)
* Use variables for font names (ideally this should be a complete font stack – e.g. `$serif: 'Merriweather', Georgia, 'Times New Roman', serif`)
* Establish base styles for body content (paragraphs, lists, etc.) so we don't have to repeat those styles for individual organisms.
* Only set a default font color for `body`, not for generic elements like (`p`, `small`, etc.)
* Create classes for header styles so the style doesn't have to be tied to the markup. For example, the following enables us to have an `<h1>` that has the same font size/weight as an `<h2>` and vice-versa, allowing more design flexibility without affecting the page hierarchy.

    ```
    h1,
    .h1 {
        font-size: 3.2rem;
        font-weight: 400;

        @mixin tablet {
            font-size: 3.8rem;
        }
    }

    h2,
    .h2 {
        font-size: 2.4rem;
        font-weight: 300;

        @mixin tablet {
            font-size: 3rem;
        }
    }
    ```