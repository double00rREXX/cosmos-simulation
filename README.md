# Solar System

An interactive history of the universe that runs in a browser. No build step and nothing to install.

- **In the Beginning:** a narrated story from the Big Bang to Earth, ending in a planet collision you control
- **Explore:** the Sun, the planets and the Moon, positioned for the current moment
- **Time Machine:** a slider on every world, from molten Earth and Pangaea to the red giant Sun
- **Go Down There:** a first-person drop in a spacesuit until something stops you
- **Collide Worlds:** a particle simulation of planets crashing into each other
- **Sagittarius A\*:** a fall into the black hole at the center of the Milky Way

## Files

| File | What it is |
| --- | --- |
| `index.html` | Main page. Opens the others inside itself |
| `begin.html` | Big Bang story |
| `drop.html` | Drops into each world |
| `collide.html` | Collision lab |
| `fall.html` | Black hole |
| `sph.js` | Collision physics, compiled to WebAssembly |
| `astronomy.js` | Planet positions |
| `web.json` | Cosmic web simulation data |
| `map/`, `voice/` | Images and narration |

Keep every file in the same place. The pages find each other by name.

## Run it locally

Opening `index.html` by double-clicking won't work, because browsers block local files from loading each other. Run this in the folder, then open http://localhost:8000

```
python3 -m http.server
```

Needs a browser with WebGL 2.

## Accuracy

Scenes are labelled as measured, simulated, leading theory, debated or illustration. Collisions use thousands of particles, so results are approximate. Landscapes and clouds in the drops are drawn from what's known, not from photos.

## Credits

- Planet maps: [Solar System Scope](https://www.solarsystemscope.com/textures/), CC BY 4.0. Neptune's color was adjusted, and the past Earth maps are made from the Earth map
- Star map: NASA's Scientific Visualization Studio
- Past continents: Matthews et al. 2016 and PALEOMAP plate models, CC BY
- [Astronomy Engine](https://github.com/cosinekitty/astronomy) by Don Cross, MIT
- Voices: Kokoro text to speech
- Built with Claude
