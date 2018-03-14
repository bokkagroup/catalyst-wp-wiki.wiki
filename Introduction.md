# Introduction

Catalyst WP is an open-source toolbox designed to improve the experience of building custom WordPress websites. Many WordPress sites get a bad rap for having poorly organized themes with logic scattered across templates and includes, or utilizing bloated and confusing visual editors to create engaging layouts. 

Catalyst WP aims to solve this by borrowing upon ideas from MVC frameworks like Rails, while striving to not compromise the default functionality and behavior of WordPress we all know and love.

### Who should use it
Catalyst WP is designed primarily for custom theme developers who want to deal with less boilerplate, write cleaner, and more organized code, and focus on adding new features to their WordPress sites right away. It's helpful if you have some familiarity with object-oriented PHP concepts. 

### What it isn't
(Want to have some info on who or types of projects it might not be suited for)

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

## Getting Started

#### Creating a new project
For new projects it is recommended you use the Catalyst WP CLI(https://github.com/bokkagroup/catalyst-wp-cli). 