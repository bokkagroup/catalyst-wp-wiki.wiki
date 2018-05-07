[Nucleus](#) provides an [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) type approach to development and models allow us to organize data and logic in a single location. 

If you've installed using the Catalyst WP CLI, or Composer, Nucleus will autoload all models from the Atom parent, and any child, themes `models/` directory. 

## Features

### Model Service

Each model is instantiated with a service class that provides access to the database and queries for all necessary data on load. For more information see working with [collections](#).

### ACF Fields

If the model represents a post or page it will automatically have all Advanced Custom Fields data attached to the model itself and be immediately available in our templates. 

## Creating a model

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

When a model is instantiated we pass in a parameter called `$data`, which is the original WordPress post object, if available. 

## Single Models

Model names names should always be **singular**, Nucleus will take care of pluralization. 

## Collections

Collections represent a group of individual instances, typically displayed as excerpts on an archive page. 

Looking at the previous book example, if we wanted to create a new [custom post type](https://codex.wordpress.org/Post_Types), for books we would add the public property `$resource` to the model: 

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

### Resource options

`labels`

`options`

`queryArgs`

## Nucleus Base Models

### Menu

### Image

## Atom Base Models

### Header

### Footer

## Examples