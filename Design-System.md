The aptly-named [Mighty Design System](https://github.com/mightandmethod/design-system) is a modular hybrid of immense power and voluptuous flexibility. 

## Structure

The Mighty Design System (hereafter referred to as **MDS**) is build akin to a Russian nesting doll. 

The outermost layer is the **Theme Layer** which handles all global styles and properties that are inherited by the rest of the app/website. These consist of, but are not limited to: colors, font families & sizing, margin, padding, borders, icons, form styles, text alignment, shadows, link styles, and more.

The middle layer is referred to as the **Layout Layer** and is responsible for two key areas: _grid layout_ and _component display_. Be it `grid-`, `flex-`, or `float-` -based, the Layout Layer determines the foundation upon which each page can be built. Likewise, components will inherit display properties from this layer. Things defined in the Layout Layer include: grid, media queries, box alignment. 

The third and final layer has been dubbed, un-ironically, the **Component Layer**. It consists of various [Atoms](http://bradfrost.com/blog/post/atomic-web-design/#atoms) and [Molecules](http://bradfrost.com/blog/post/atomic-web-design/#molecules) with the occasional [Organisms](http://bradfrost.com/blog/post/atomic-web-design/#organisms) thrown in for good measure. 

## Using the MDS

_tbd_