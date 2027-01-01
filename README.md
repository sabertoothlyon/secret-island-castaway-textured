# Secret Island Castaway — Textured

Textured clone of [secret-island-castaway](https://github.com/sabertoothlyon/secret-island-castaway) (original untouched). Same first-person survival + pirate gameplay on Secret Island, Kualoa: wash up, gather coconuts, fish and driftwood, build a shelter and fire, light a signal fire (or fire the pirate cannon), get rescued.

**Play:** https://sabertoothlyon.github.io/secret-island-castaway-textured/

What changed: every surface now wears a procedural texture painted in code on `<canvas>` at load — sand speckle, grass blades, ground detail over the vertex-coloured terrain, wood planks with grain/knots/nails, palm bark rings, frond leaflets, thatch, faceted rock, woven sailcloth with seams and a patch, and water ripples — plus matching bump maps. No image files were added; gameplay, phone joystick UI and lazy-loaded rigged pirate GLBs are unchanged.

- Phone: joystick + drag to look, tap to gather/build
- Desktop: WASD + mouse, E to interact, Shift to hurry
- Hunger / thirst / energy / health, day-night cycle, trade showers and mist
- Boids fish in the shallows, footprints in the sand, pirate wreck, treasure, gunpowder barrels, parrot

Single HTML file + bundled Three.js fallback. No accounts, no tracking, runs on-device.
