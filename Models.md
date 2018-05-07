[Nucleus](#) provides an [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) type approach to development, and models allow us to organize logic in a single location for improved maintainability and re-use. 

If you've installed using the Catalyst WP CLI, or Composer, Nucleus will autoload all models from the Atom parent, and any child, themes `models/` directory. 

## Features

### Model Service

Each model is instantiated with a service class that provides access to the database and queries for all necessary data on load. For more information see working with [collections](#).

### ACF Fields

If the model represents a post or page it will automatically have all Advanced Custom Fields data attached to the model itself and be immediately available in our templates. 

## Creating models

Model names names should always be **singular**, Nucleus will take care of pluralization. 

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

## Nucleus Base Models

Several base models are available to provide an interface for common WordPress related functions. 

### Menu

See the [wiki page](https://github.com/bokkagroup/catalyst-wp-wiki/wiki/Menus) for more information.

### Image

## Atom Base Models

### Header

### Footer
