# horizontal-slider

Source: [entry page](index.html).

## Check the detail overlay's closed focus state

[main.css](main.css) gives `.more` a zero height and hidden overflow when closed, then expands it through `.more.opened`. That clips contents visually but does not automatically hide descendants from accessibility APIs or remove interactive descendants from tab order. When wiring the prototype's overlay, explicitly manage its hidden and focus state and return focus to the menu control on close.
