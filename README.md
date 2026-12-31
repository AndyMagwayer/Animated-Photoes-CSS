# Animated-Photoes-CSS

Open [index.html](index.html) to inspect the browser exercise.

## Separate animation of movement from transitions on hover

[styles.css](styles.css) gives `.image-card` the shorthand `transition: .3s linear`, which defaults to transitioning all animatable properties. The current lift changes `transform`, but adding hover border, width or shadow declarations in a derivative would also animate those changes. Limit the transition to `transform` when the desired motion is only the lift; compare a temporary border-color or size change in DevTools before embedding the cards in a responsive layout.
