Flexbox

1. display
* This defines a flex container; inline or block depending on the given value. It enables a flex context for all its direct children. Input of flex or inline-flex.

2. order
* By default, flex items are laid out in the source order. However, the order property controls the order in which they appear in the flex container. Default is 0.

3. flex-direction
* This establishes the main-axis, thus defining the direction flex items are placed in the flex container. Flexbox is (aside from optional wrapping) a single-direction layout concept. Think of flex items as primarily laying out either in horizontal rows or vertical columns.
  * row (default): left to right in ltr; right to left in rtl
  * row-reverse: right to left in ltr; left to right in rtl
  * column: same as row but top to bottom
  * column-reverse: same as row-reverse but bottom to top

4. flex-grow
* This defines the ability for a flex item to grow if necessary. It accepts a unitless value that serves as a proportion. It dictates what amount of the available space inside the flex container the item should take up. If all items have flex-grow set to 1, the remaining space in the container will be distributed equally to all children. If one of the children has a value of 2, the remaining space would take up twice as much space as the others (or it will try to, at least). Default is 0.

5. flex-wrap
* By default, flex items will all try to fit onto one line. You can change that and allow the items to wrap as needed with this property.
  * nowrap (default): all flex items will be on one line
  * wrap: flex items will wrap onto multiple lines, from top to bottom.
  * wrap-reverse: flex items will wrap onto multiple lines from bottom to top.

6. flex-shrink
* This defines the ability for a flex item to shrink if necessary. Defaults at 1, negative is invalid.

7. flex-basis
* This defines the default size of an element before the remaining space is distributed. It can be a length (e.g. 20%, 5rem, etc.) or a keyword. The auto keyword means "look at my width or height property" (which was temporarily done by the main-size keyword until deprecated). The content keyword means "size it based on the item's content" - this keyword isn't well supported yet, so it's hard to test and harder to know what its brethren max-content, min-content, and fit-content do. Input of "length | auto" default is auto. 0 doesn't count extra space around content.

8. See more at
* https://css-tricks.com/snippets/css/a-guide-to-flexbox/

9. Templating at
* https://tutorialzine.com/2015/01/learn-handlebars-in-10-minutes