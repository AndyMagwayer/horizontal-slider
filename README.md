# horizontal-slider

Open [index.html](index.html) for the standalone browser demo.

## Keep the menu and star glyphs visible without an icon font

[index.html](index.html) uses empty `i` elements with `fas fa-bars` and `fa-regular fa-star` classes but links only its own stylesheet. Missing glyphs therefore do not necessarily indicate that the menu logic is broken. Use an explicit text label for the menu, and supply a compatible icon dependency or inline icons with meaningful text equivalents. Check both the glyph and the separately implemented expanded state.

Source-level review; browser behavior not tested.
