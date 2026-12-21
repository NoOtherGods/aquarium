# aquarium

Living abyss: a deep-sea aquarium drawn entirely in coloured ASCII characters on black. Open `index.html` in any browser with WebGL 2; there is nothing to install or build.

Five animals share one body of water: a siphonophore, the abyssal lantern, a vampire squid, a glass squid and a leviathan.

- **Movement:** each animal picks its own places to go. The lantern moves by real thrust from each squeeze, the glass squid fills and jets, the vampire squid opens and snaps shut its cloak.
- **Water:** threads and tentacles are chains of points carried by a shared current. Passing animals stir it.
- **Light:** an animal that flashes is answered by the others, nearest first.
- **Watching:** tap an animal (or use the bar, a swipe or the arrow keys) to visit it. Tap open water to go back.

The 3D scene is rendered with WebGL at 2x4 samples per character. For every cell, the character whose ink best matches the shape and brightness is chosen from a hand-picked set of mostly strokes.

Earlier versions (reef scene, single lantern, one-colour and braille styles) are in the git history.
