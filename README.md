# Animated-Photoes-CSS

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Check the total width before choosing a card size

With four 240px cards and three -50px overlap margins, the nominal row width is 810px before any flex shrink. In [styles.css](styles.css) the row has no wrap or responsive breakpoint. Compare a wide viewport and a 375px viewport, using the computed width of each card and the horizontal scroll extent to spot crowding. An image that looks clipped can be a consequence of the card layout, not the source asset.
