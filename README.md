# horizontal-slider

Browser prototype. See [index.html](index.html) for the entry page.

## Check staggered delays before adding a card

[`index.html`](index.html) assigns five cards delay values `-1`, `0`, `1`, `2`, and `2`. [`main.css`](main.css) uses a 15-second animation and `calc(3s * var(--delay))`, except that the last child negates the delay, giving it -6s rather than +6s. The equal inline delay values therefore do not imply equal effective timing. If adding or reordering cards, recompute the resulting stagger including the last-child exception, then compare all cards over a complete loop.
