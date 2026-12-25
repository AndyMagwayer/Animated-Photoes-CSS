# Animated-Photoes-CSS

Open [index.html](index.html) to inspect this browser exercise.

## Check overlap painting order during the lift

In [styles.css](styles.css), `.image-card` is positioned relatively, while its hovered state moves up by 24px without assigning a higher stacking order. When later siblings overlap it, check which card paints in front along the shared edge. If the lifted card must come to the foreground, compare a temporary hover `z-index` in DevTools without changing the negative margins.
