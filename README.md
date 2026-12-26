# ASHFALL: Wilds of Aster

Ashfall is an original browser-playable survival-game prototype, not a complete premium open-world production. The current public baseline is hosted on GitHub Pages: https://devraut709-creator.github.io/ashfall-wilds/ . The new workspace changes described below are local and have not been published.

## Run locally

Serve `outputs/` over HTTP; ES modules do not work reliably from `file://`.

```powershell
cd outputs
python -m http.server 8000
```

Open `http://localhost:8000`. Three.js is loaded from jsDelivr; title art and fonts use external services.

## Controls

- **WASD** move; **mouse** look; **Shift** sprint; **Space** jump.
- **E** gather, talk to Mira, or bond a nearby friendly creature. **F** attack a hostile. **M** opens the map; **Esc** pauses.
- The pause screen can save inventory, quest progress, collected pickups, position, and a bonded companion to local browser storage.

## Current vertical slice

- Title screen, pause/settings, responsive HUD, map, and browser-local save.
- Third-person movement, ground-aware jumping, smoothed acceleration, forest-trunk collision, and a camera that checks tree geometry and ground height.
- Forest/coast prototype, lake, cave, ruins, resources, and day/night lighting.
- Kael and Mira procedural characters with facial cues and simple pivot-based limb motion.
- Three procedural creature silhouettes, basic wandering/hostile behavior, bonding, and following.
- Gathering, simple knife combat, and three-step objective progression.
- Local source now includes deterministic procedural ground/bark textures, clustered instanced tree crowns, and four graphics presets (Low, Medium, High, Ultra).

## Still below the intended quality bar

The characters and creatures are still procedural placeholder models, not production-ready authored rigs. Their animation set, creature variety/AI, full survival systems, crafting/building, swimming, other biomes, cinematic intro, high-quality water, weather/particles, and audio remain incomplete. The current graphics changes are not yet visually reviewed in a running local build and are not published. No FPS result is claimed. See `QUALITY_AUDIT.md` for the evidence-based baseline and corrected work order.

## Architecture

`index.html` provides screens and controls, `style.css` provides the interface, and `game.js` contains Three.js scene construction, actors, input, interactions, and saves. No third-party model files are included. The source uses original procedural geometry and texture generation.
