# ASHFALL: Wilds of Aster

A browser playable vertical slice of an original stylized creature-survival game. This is a field test, not the full production scope from the brief.

## Run

Serve this directory over HTTP (ES modules do not work reliably from `file://`), then open the local address in a WebGL-capable desktop browser. For example, with Python installed, run `python -m http.server 8000` from this directory and open `http://localhost:8000`.

Three.js is loaded from jsDelivr and the title art and fonts are loaded from Unsplash and Google Fonts. Those services must be reachable. No third-party model assets are included; the world and characters are generated from original shared primitives in `game.js`.

## Controls

- **WASD** move; **mouse** look (click the game to capture pointer); **Shift** sprint; **Space** jump.
- **E** gather a nearby resource, speak to Mira, or bond a nearby friendly creature. **F** swing the field knife at a hostile. **M** opens the map; **Esc** pauses.
- Save from the pause menu. Save data stays in browser local storage.

## Implemented in this slice

- Full title screen, pause screen, responsive HUD, map overlay, quality selector, and local save/continue.
- Third-person camera and movement with sprint stamina and jump.
- Forest and ocean coast environment with a large old tree, lake, beach, ruins, cave, bamboo-like grove, resource pickups, and atmospheric day/night lighting.
- Original Kael and Mira character silhouettes; Mira dialogue and follow behavior.
- Three creature silhouettes, idle wandering, one hostile creature, basic knife combat, creature bonding and following.
- Wood and stone gathering and objective progression.

## Pending

The other biomes, parachute cinematic, polished rigged character and creature animations, proper navigation, swimming, inventory/crafting/building, full survival stats, work scheduling, breeding, bosses, world streaming, and the planned larger roster are not implemented. Current character and creature meshes are stylized procedural shapes, not production-ready rigged assets. Graphics quality currently changes resolution and shadow map size only.

## Architecture and deployment

One Three.js WebGL renderer; `index.html` contains the screens, `style.css` the presentation, and `game.js` the world, actors, input, interactions, lighting, and save logic. The workspace started empty and contained no Cloudflare project configuration or Wrangler CLI. The game has not been built, browser-tested, profiled, or deployed in this environment, so there is no verified Cloudflare URL or FPS measurement to report. Before deployment, bundle Three.js locally, verify browser behavior and controls, and connect the project to the intended Cloudflare Pages account.
