# Animated-Photoes-CSS

Open [index.html](index.html) to inspect the browser exercise.

## Distinguish a hover preview from a clickable card

The `.image-card` rule in [styles.css](styles.css) uses `cursor: pointer`, but [index.html](index.html) places each image inside a plain `div`, without a link, button or script. Click a card while inspecting the page: the lift is visual only, and the pointer does not indicate a destination. For decorative previews use a neutral cursor; when the design actually navigates, use a named anchor rather than adding click handling to the existing `div`.
