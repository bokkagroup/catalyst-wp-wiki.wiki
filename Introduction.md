Catalyst WP is an open-source toolbox designed to improve the experience of building custom WordPress websites. Many WordPress sites get a bad rap for having poorly organized themes with logic scattered across templates and includes, or utilizing bloated and confusing visual editors to create engaging layouts. 

Catalyst WP aims to solve this by borrowing upon ideas from MVC frameworks like Rails, while striving to not compromise the default functionality and behavior of WordPress we all know and love.

### Who should use it
Catalyst WP is designed primarily for custom theme developers who want to deal with less boilerplate, write cleaner and more organized code, and focus on adding new features to their WordPress sites right away. While you certainly could use these tools to build a simple blog, the real power comes when utilizing WordPress as a CMS. 

It's also helpful if you have some familiarity with object-oriented PHP concepts, although it's not entirely necessary.

### What it isn't
Atom isn't a starter theme that you can activate to have a polished, user-ready website. While some base styles are provided, it is essentially a foundation for you to begin adding features and your own custom styles to. Atom doesn't utilize the WordPress Customizer, or complex settings pages, to define your look and feel – this is all done through the child theme. 

### Advanced Custom Fields

While not required, many of the benefits of Atom and Nucleus derive from the plugin [Advanced Custom Fields](https://www.advancedcustomfields.com/). 

## Tools

**The Catalyst WP toolbox is comprised of 2 main parts:**

* **[Atom](https://github.com/bokkagroup/atom)** Parent theme that provides out of the box UI elements, known as organisms, built-in helpers, and more. 

* **[Nucleus](https://github.com/bokkagroup/nucleus)** The plugin that glues all the tools together, providing base classes for easy access to ACF data and Handlebars template loading.

### Additional Resources

* **[Catalyst WP CLI](https://github.com/bokkagroup/catalyst-wp-cli)** Scaffold and manage MVC classes and VVV environments (Docker WP support coming soon).

* **[Catalyst WP Boilerplate](https://github.com/bokkagroup/catalyst-wp-boilerplate)** Project boilerplate for getting a new Catalyst WP WordPress project running in minutes. 

* **[Atom Child](https://github.com/bokkagroup/atom-child)** Bare-bones child theme for Atom. 