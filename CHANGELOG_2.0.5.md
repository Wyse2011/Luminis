## 2.0.5
**Fixes**
- Random players, minions and NPCs could glow in white blobs, or turn black in patches (gear, skin,
  hair), when Luminis was installed. The shaders now only glow for materials that carry Luminis
  settings (safety key), and the glow value is cleaned and capped so broken values can't bloom or
  blacken a material.
- Hue cycle turned a whole material black when the glow source had pure gray, black or white pixels.
- The build stops if the game moves the material settings the Luminis shaders read.

Everyone who has Luminis installed should update: the fix applies to what you see.
