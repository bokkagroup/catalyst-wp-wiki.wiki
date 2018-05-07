Our front-end code is organized based on the principles of Brad Frost's [atomic design](http://atomicdesign.bradfrost.com/). Atomic design is a methodology that breaks down a user interface into a hierarchical pattern, giving us a logical way of structuring the pieces that comprise the UI. This enables us to create more modular and well organized code because components can be reused in different combinations throughout the site, which leads to greater efficiency and consistency in UI development.

We highly recommend further reading on [atomic design](http://atomicdesign.bradfrost.com/), but here's a basic overview of the types of components and how we aim to use them within the Atom theme.

## Atomic design components

### Atoms
Atoms are the smallest chunks of a web site. Examples include basic HTML elements such as buttons, inputs, labels, etc. These pieces may have their own styles, but in general don't function as standalone units — they are the building blocks that make up the bigger components.

### Molecules
Molecules are simple combinations of atoms — e.g. an image and caption, or an article header that consists of a title, date, and author. These are still fairly generic, again with the idea that they can be mixed and matched to build organisms. The line between molecules and atoms isn't necessarily strict; in the end, the most important thing is organizing things in a way that's consistent within your specific project and makes sense to the team that will be working on it.

### Organisms
The next level up within the hierarchy is the organism, comprised of groups of atoms and molecules. Organisms can range from minimal, such as a "card" organism consisting of an image, title, subtitle, and description, to something more complicated like a site's header with a logo, navigation menu, and other items. This part of atomic design can be particularly handy and time-saving when it comes to building out pages that reuse the same organisms in different combinations — this affords great flexibility as well as visual consistency.

### Layouts
A layout is a configuration of organisms and/or molecules and atoms, such as a timeline that displays a bunch of card organisms. One benefit of identifying this type of component within the hierarchy is that we can apply specific styles to organisms/molecules/atoms when they occur within the context of that layout.

### Pages
Pages are complete pages of a site, consisting of any number of smaller components. The Atom theme includes an "Organisms" page template, which works as a generic template for organism-based pages. With the help of ACF Pro's repeater functionality, you can create new pages via the WordPress admin dashboard using any combination of organisms, without having to touch any code.

You might also have custom page templates to fit your site's needs, such as a post archive page, which could include the site's header, a brand window, a list of posts with excerpts and thumbnails, and the site's footer. As with layouts, we can apply specific styles to components of a page, so we're able to reuse and customize components as needed instead of completely re-writing them.

## Code considerations
We've structured the Atom theme's base UI components in a way that reflects these atomic design principles. Handlebars templates are broken down into atoms, molecules, organisms, layouts, and pages (and HTML elements are given class names to reflect this), and the same goes for our CSS files. This helps speed up development since it's easy to figure out where to find a particular template and the corresponding styles within our folder hierarchy. If you're customizing the Atom theme or building a child theme, we encourage working within this structure, as we've found that it's a practical and efficient approach to UI development.
