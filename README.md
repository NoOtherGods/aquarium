# aquarium

An animated deep-sea aquarium drawn entirely in text characters. Open `index.html` in any browser with WebGL 2; there is nothing to install or build.

How a frame is made:

1. A 3D scene (jellyfish, reef, kelp, fish, marine snow) is rendered with WebGL at 2x4 samples per character.
2. Glow, tone and local contrast are applied.
3. For every cell, all 95 printable ASCII characters are compared with the 8 samples, and the one whose ink best matches the shape and brightness is chosen.
4. The chosen characters are drawn from a glyph sheet made with the system monospace font.

Three species (`#sea-nettle`, `#moon-jelly`, `#abyssal-lantern`) and three character styles can be switched from the bar at the bottom, which hides when idle.
