# ASHFALL: Wilds of Aster

A browser-playable vertical slice of an original stylized creature-survival game. This is a field test, not the full production scope from the brief.

## Play online

https://devraut709-creator.github.io/ashfall-wilds/

GitHub Pages deployment completed successfully. Verified in Chrome: the title screen loads, **Play** enters the game, and **E** opens Mira's dialogue. Three.js loads from jsDelivr; title art and fonts load from Unsplash and Google Fonts, so those services must be reachable.

## Run locally

Serve this directory over HTTP (ES modules do not work reliably from [4mfile://[0m), then open the local address in a WebGL-capable desktop browser. For example, run [4mpython -m http.server 8000[0m from this directory and open [4mhttp://localhost:8000[0m.

No third-party model assets are included; the world and characters are generated from original shared primitives in [4mgame.js[0m.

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

The other biomes, parachute cinematic, polished rigged character and creature animations, proper navigation, swimming, inventory/crafting/building, full survival stats, work scheduling, breeding, bosses, world streaming, and the planned larger roster are not implemented. Current character and creature meshes are stylized procedural shapes, not production-ready rigged assets. Graphics quality currently changes resolution and shadow map size only; performance has not been profiled.

## Architecture and deployment

One Three.js WebGL renderer; [4mindex.html[0m contains the screens, [4mstyle.css[0m the presentation, and [4mgame.js[0m the world, actors, input, interactions, lighting, and save logic. The public repository is deployed from the [4mmain[0m branch with GitHub Pages.
