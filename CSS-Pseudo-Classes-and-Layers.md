## Layers

CSS gives you opportunity to create layers of various divisions. The CSS layers refer to applying the z-index property to elements that overlap with each other.

The z-index property is used along with the position property to create an effect of layers. You can specify which element should come on top and which element should come at bottom.

A z-index property can help you to create more complex webpage layouts.

## Pseudo Classes

CSS pseudo-classes are used to add special effects to some selectors. You do not need to use JavaScript or any other script to use those effects. A simple syntax of pseudo-classes is as follows −

`selector:pseudo-class {property: value}`

CSS classes can also be used with pseudo-classes −

`selector.class:pseudo-class {property: value}`


The most commonly used pseudo-classes are as follows −

1. **:link** - Use this class to add special style to an unvisited link.
2. **:visited** - Use this class to add special style to a visited link.
3. **:hover** - Use this class to add special style to an element when you mouse over it.
4. **:active** - Use this class to add special style to an active element.
5. **:focus** - Use this class to add special style to an element while the element has focus.
6. **:first-child** - Use this class to add special style to an element that is the first child of some other element.
7 **:lang** - Use this class to specify a language to use in a specified element.


While defining pseudo-classes in a <style>...</style> block, following points should be noted −

* a:hover MUST come after a:link and a:visited in the CSS definition in order to be effective.
* a:active MUST come after a:hover in the CSS definition in order to be effective.
* Pseudo-class names are not case-sensitive.
* Pseudo-class are different from CSS classes but they can be combined.