# Animated-Photoes-CSS

Open [index.html](index.html) to inspect the browser exercise.

## Check asset weight before adding gallery items

The first image in [index.html](index.html), `698363.png`, occupies 8,117,352 bytes in the repository, while every card in [styles.css](styles.css) is only 240 CSS pixels wide. On a cold load, use the Network panel to compare image transfer sizes before blaming the hover effect for slow first paint. For a derivative, consider independently licensed resized variants appropriate to the rendered width and device pixel ratio; keep the original asset intact.
