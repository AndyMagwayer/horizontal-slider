# horizontal-slider

## Diagnose styles lost in older engines

[main.css](main.css) nests component rules within `.profile-card` and uses `&` in its nested selectors. The [entry page](index.html) loads that file directly. If the outer shell renders but inner styling is missing in an older browser, check CSS nesting support before changing the markup; reuse in older targets may need flattened selectors.
