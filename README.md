# Overlapping photo cards: layout notes

Open [index.html](index.html) to inspect the stacked row. In [styles.css](styles.css), each card after the first has a negative left margin of 50 px. Hovering a card moves it up by 24 px; that rule does not reorder the cards.

To make the cards overlap less, reduce the negative margin and compare how much of each image remains visible. The checked-in selector meant for horizontal movement does not select another `.image-card`; the reliable effect in this snapshot is the lift. Use your own licensed images when reusing the layout.
