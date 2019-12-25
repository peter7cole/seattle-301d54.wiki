Flexbox

1. display
* This defines a flex container; inline or block depending on the given value. It enables a flex context for all its direct children.

2. order
* By default, flex items are laid out in the source order. However, the order property controls the order in which they appear in the flex container.

3. flex-direction
* This establishes the main-axis, thus defining the direction flex items are placed in the flex container. Flexbox is (aside from optional wrapping) a single-direction layout concept. Think of flex items as primarily laying out either in horizontal rows or vertical columns.
  * row (default): left to right in ltr; right to left in rtl
  * row-reverse: right to left in ltr; left to right in rtl
  * column: same as row but top to bottom
  * column-reverse: same as row-reverse but bottom to top

4. flex-grow
* This defines the ability for a flex item to grow if necessary. It accepts a unitless value that serves as a proportion. It dictates what amount of the available space inside the flex container the item should take up. If all items have flex-grow set to 1, the remaining space in the container will be distributed equally to all children. If one of the children has a value of 2, the remaining space would take up twice as much space as the others (or it will try to, at least).

5. flex-wrap
* By default, flex items will all try to fit onto one line. You can change that and allow the items to wrap as needed with this property.
  * nowrap (default): all flex items will be on one line
  * wrap: flex items will wrap onto multiple lines, from top to bottom.
  * wrap-reverse: flex items will wrap onto multiple lines from bottom to top.