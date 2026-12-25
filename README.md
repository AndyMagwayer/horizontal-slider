# horizontal-slider

CSS-driven destination-card carousel. [HTML](index.html) · [CSS](main.css).

## Pointer interaction versus keyboard focus

The `animate` keyframes make a card interactive (`pointer-events: auto`) only around the front-facing 25–40% interval; adjacent stages set `pointer-events: none`. `.outer:hover .card` pauses animation for a pointer user. Neither `pointer-events: none` nor opacity removes focusable links from keyboard navigation. Test Tab order through a full animation cycle before reusing this component, and consider a focus pause rule plus explicit inactive-card focus management. These are future enhancements, not features already implemented.
