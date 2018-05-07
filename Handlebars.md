Catalyst WP is set up to allow us to build templates with [Handlebars](http://handlebarsjs.com/). If you're not already familiar with Handlebars, we recommend checking out the website to learn the basics and explore more in-depth documentation. Below are few things to keep in mind while working with templates and Handlebars within the Catalyst WP ecosystem.

* Handlebars templates are logicless. This helps to enforce **separation of concerns**, requiring you to restrict logic to your [models](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/Models) and use templates only to control the presentation. The result is templates that are cleaner and easier to read.

* Handlebars HTML-escapes values returned by an `{{expression}}`. To avoid HTML-escaping, use the "triple-stash", `{{{`. This will likely come in handy for rich text or WYSIWYGs such as `{{{post_content}}}`.

* Handlebars has several [built-in helpers](https://handlebarsjs.com/block_helpers.html) that will likely come in handy for controlling the output of data in your templates: `with`, `each`, `if`, and `unless`. Check out the [documentation](https://handlebarsjs.com/block_helpers.html) for more details on how these work.

* The Nucleus plugin automatically attaches [ACF](https://www.advancedcustomfields.com/) fields to your model, so you can access ACF field data in your templates by using expressions such as `{{field_name}}`. This will work pretty seamlessly out-of-the-box with fields that return a single value or an array.

**Example:** Say we have a [repeater](https://www.advancedcustomfields.com/resources/repeater/) field called `links`, with sub-fields `title` and `url`. We want to output an unordered list of these links. Using standard WordPress templating, our code would look like this:

```
<?php if( have_rows('links') ): ?>

  <ul>

  <?php while( have_rows('links') ): the_row();
    $title = get_sub_field('title');
    $url = get_sub_field('url');
    ?>

    <li>
      <a href="<?php echo $url; ?>"><?php echo $title; ?></a>
    </li>

  <?php endwhile; ?>

  </ul>

<?php endif; ?>
```

Within the Catalyst WP framework, we can accomplish the same thing using significantly less code, which is also more readable:

```
<ul>
  {{#each links}}
    <li>
      <a href="{{url}}">{{title}}</a>
    </li>
  {{/each}}
</ul>
```
