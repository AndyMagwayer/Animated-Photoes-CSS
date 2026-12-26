# Animated-Photoes-CSS

Open [index.html](index.html) to inspect this browser exercise.

## Validate the gallery container before extending it

[index.html](index.html) opens `.images-container` but ends the body without closing that wrapper. Browsers recover the structure at the end of the document; when adding a caption or footer, close the container explicitly first. Inspect the Elements tree: a footer accidentally nested in this flex container would be treated as an extra item rather than content below the gallery.
