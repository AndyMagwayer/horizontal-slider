# horizontal-slider

Source: [entry page](index.html).


## Check the second heading's reserved space

[main.css](main.css) reserves 16em of space above `.profile-card h2`, while the rotating images have their own absolutely positioned 16em-high boxes. If adding content above the carousel or changing heading font size, inspect the gap between the last part of the image and the Popular heading. Absolute images do not reserve normal-flow height, so align the content reservation with the actual image area.
