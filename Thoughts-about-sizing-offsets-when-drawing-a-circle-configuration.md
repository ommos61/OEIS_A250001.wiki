## non-intersecting circles

In the initial case only non-intersecting circles will be drawn. This section documents how the sizing and offset for drawing the circles works.

The following rules apply to sizing of circles:
* The basis is that the smallest circle is at the deepest nesting level and get the radius 1.
* Circles on the same level get the same radius.
* Circles on the same level are separated by 0.5 radius
* A circle has 1 radius (of the child) internal separation from the content
* Circles that contain other circles thus have a radius of 0.5 * (2 * n + 0.5 * (n - 1)) + 1