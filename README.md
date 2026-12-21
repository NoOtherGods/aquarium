# aquarium

Abyssal lantern: a small luminous jellyfish drifting in blackness, drawn entirely in ASCII characters. Open `index.html` in any browser with WebGL 2; there is nothing to install or build.

How a frame is made:

1. The jellyfish, its tentacles (simulated in moving water), a soft veil of light and a few sparks are rendered with WebGL at 2x4 samples per character. Everything emits light; nothing is lit from outside.
2. Invalid pixels are dropped, then glow and local contrast are applied.
3. For every cell, the character from a hand-picked set of strokes whose ink best matches the shape and brightness is chosen.
4. The characters are drawn from a glyph sheet made with the system monospace font.

A bar at the bottom changes character style and size, and hides when idle. If the device cannot keep up, characters grow slightly.
The earlier reef scene with three species is in the git history.
