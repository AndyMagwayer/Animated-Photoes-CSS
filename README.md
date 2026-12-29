# Animated-Photoes-CSS

Open [index.html](index.html) to inspect this browser exercise.

## Avoid page-wide styles when embedding the gallery

[styles.css](styles.css) begins with a universal margin and padding reset and centers the entire `body` as a flex container. Copying those declarations into an existing page changes every section's default spacing and makes every direct body child another flex item. For an embedded gallery, scope the reset and centering to a dedicated component wrapper; compare a test heading or footer outside the wrapper to confirm it has not joined the photo row.
