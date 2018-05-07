[Nucleus](#) provides an [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) type approach to development, and models allow us to organize logic in a single location for improved maintainability and re-use. 

If you've installed using the Catalyst WP CLI, or Composer, Nucleus will autoload all models from the Atom parent, and any child theme, `models/` directory. 

## Features

### Model Service

Each model is instantiated with a service class that provides access to the database and queries for all necessary data on load. For more information see working with [collections](#).

### ACF Fields

If the model represents a post or page it will automatically have all Advanced Custom Fields data attached to the model itself and be immediately available in our templates. 

## Creating models

Model names should always be **singular**, Nucleus will take care of pluralization. 

### Single Models

To create a new model called `Book` in a child theme: 

```
<?php

namespace CatalystWP\AtomChild\models;

class Book extends \CatalystWP\Nucleus\Model
{
    public function initialize($data = array())
    {
        // Add or update model data before being rendered
    }
}
```

> Note: When a model is instantiated we pass in a parameter called `$data`, which is the original WordPress post object, if available. 

Any properties set on this model will be passed to the [controller](#) and made available in our [view](#). 

### Collections

Collections represent a group of individual instances, typically displayed as excerpts on an archive page. 

Looking at the previous book example, if we wanted to create a new [custom post type](https://codex.wordpress.org/Post_Types) for books, we would add the public property `$resource` to the model: 

```
<?php

namespace CatalystWP\AtomChild\models;

class Book extends \CatalystWP\Nucleus\Model
{
    public static $resource = array(
        'labels' => array(),
        'options' => array(
            'supports' => array('title', 'editor'),
            'menu_icon' => 'dashicons-book-alt',
            'rewrite' => array(
                'slug' => 'books'
            )
    ));

    public static $allowed = array(
        'ID',
        'post_title'
    );

    public function initialize($data = array())
    {
    }
}
```

#### Resource options

`labels` 

Leave this option empty and Nucleus will use the singular model name to automatically generate all of the necessary singular and plural [label](https://codex.wordpress.org/Function_Reference/register_post_type#labels) values. You can also pass an array of custom label values to override defaults. 

`options`

Accepts an array of options used to [register the custom post type](https://codex.wordpress.org/Function_Reference/register_post_type) for a collection. 

`queryArgs`

When registering a model as a collection Nucleus uses a service to query the necessary data for each post and page. This option allows for additional arguments to be passed to the `WP_Query` class, such as changing `posts_per_page` or setting custom category filters. You can pass the same arguments to this as you would the [WP_Query](https://codex.wordpress.org/Class_Reference/WP_Query) class. 

#### Allowable properties

The `$allowed` property defines which properties of the model we want to make available in our template by filtering out those we don't commonly use in the front-end, such as `guid` or `ping_status`. 

Omitting this option will result in the model containing all default `WP_Post` object properties, in addition to ACF or other custom properties. 

## Nucleus Base Models

Several base models are available to provide an interface for common WordPress related functions. 

### Menu

See the [menus wiki page](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/Menus) for more information.

### Image

We frequently need to get an image source, or multiple sources, from an attachment ID. 

For example, if we had a custom field for `cover_image_id` on our `Book` model, we could set the `cover_image` property for each book as so: 

```
<?php

namespace CatalystWP\AtomChild\models;

class Book extends \CatalystWP\Nucleus\Model
{
    public function initialize($data = array())
    {
        $this->setCoverImage();
    }

    public function setCoverImage()
    {
        if (isset($this->cover_image_id)) {
            $this->cover_image = new Image($this->cover_image_id);
        }
    }
}
```

The newly created image instance has 3 properties: 

* `sizes` An array of all available sizes for this images

* `caption` The image caption

* `src` The image source path, set to `full` by default

We can choose to use a different image source, a thumbnail for example, by calling the `setSrc` method and passing it an image size:

```
$this->cover_image->setSrc('thumb');
```

## Atom Base Models

The Atom theme includes models for common layout elements, such as a site header and footer. 

### Header

The `Header` model by default has 2 properties, `menu` and `logo`. You will want to override these properties with your own logo image and menu when utilizing within a child theme. 

### Footer

The `Footer` model by default has 3 properties, `menu`, `year`, and `options`. 

* `year` Utilizes the PHP date function to dynamically set a copyright year

* `menu` Secondary footer navigation menu, by default set to _primary_

* `options` An instance of the [`Options` model](https://github.com/bokkagroup/atom/blob/master/models/Options.php), which is used to define common global site options such as social media or legal links. 