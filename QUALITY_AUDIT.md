# Ashfall Visual Quality Audit

## Evidence and scope

The public baseline was inspected in Chrome on 2026-12-27. Its gameplay screenshot showed a flat green clearing, repeated cone crowns, primitive human silhouettes, primitive creatures and a high/distant camera. `game.js`, `index.html`, `style.css` and `README.md` were also inspected. The scores below describe that **pre-local-change baseline**. They are comparative internal ratings, not claims of parity. `N/A` means a system is absent or the screenshot does not support a defensible score.

Reference: [Palworld's official Steam page](https://store.steampowered.com/app/1623730/Palworld/). The goal is comparable visual richness and production polish, with original Ashfall designs and assets.

## Baseline ratings and actions

| Category | Baseline | Evidence and correction |
|---|---:|---|
| Characters, proportions, faces, clothing and equipment | 1–2/10 | Screenshot shows cylinder/sphere bodies, blank faces and no rig. Local code now adds separate clothing/skin/boot materials, eyes, nose and shoulder/limb pivots with simple walk motion. This remains proxy geometry; replace it with original rigged hero assets. |
| Creature design, proportions, faces, materials and animation | 2/10 | Screenshot shows shared rounded primitive bodies and limited species differences. Local code differentiates back plating/spines on Brambleback. All three remain placeholder models without authored rigs or animation sets. Replace with distinct original creature models and clips. |
| Ground and bark texture/material response | 1/10 | Baseline screenshot was almost a single green color; old source used flat materials. Local source now generates deterministic mottled ground and grooved bark canvas textures. There are no authored normal/roughness maps. Capture close and wide views before scoring again. |
| Trees, foliage and forest floor | 1–2/10 | Baseline crowns were pointed and repetitive; grass was scattered cones. Local crowns are clustered broadleaf shapes stored in instanced batches; sphere geometry is smoother. Ground dressing is now sampled to the terrain. More species, logs, ferns, moss and authored leaf textures are still needed. |
| Terrain, shoreline, rocks and placement | 2/10 | Baseline coastline was obscured by oversized ground planes and actors/pickups could float or sink. Local terrain now blends down into a beach/ocean edge; ground height is shared by player, companion, creatures, rocks, grass and pickups. Player boundary is kept on land because swimming is absent. |
| Lighting, shadows, water and atmosphere | Lighting 4/10; water N/A | Baseline used a dynamic directional light and shadows but read flat. Local work does not yet add global illumination, normal-mapped water, clouds or weather. Needs a coast capture and lighting pass. |
| Animation, physics and combat | 2/10 | Baseline had bobbing and basic following. The bob had been accumulating into root position, and attack range ignored facing. Local code removes root drift, adds smoothed movement, pivot limb swings, ground-aware jump/landing, tree collision, facing-checked hits and outward knockback. This is not a complete animation or physics system. |
| Camera | 3/10 | Baseline frame was high and distant. Local camera is closer/lower and raycasts against tree trunks/canopies while respecting ground height. It still lacks full character/terrain collision handling and has not been captured after the change. |
| UI | 6/10 | Baseline hierarchy was coherent and readable. Four quality choices now map to explicit pixel-ratio and shadow-map values. Performance has not been measured, so Ultra is not a promise of a particular frame rate. |
| Audio, weather, particles, cinematic intro | N/A | Not present or not evidenced. These remain incomplete. |
| Crafting, building, full survival, multiplayer, world streaming | N/A | Not present in this vertical slice. Not scored as visual quality. |

## Corrections applied in local source

- Fixed the runaway walking bob: animation no longer accumulates height into player root position.
- Added shared terrain-height sampling and grounded state for jumps, reducing floating/sinking on the current terrain.
- Added acceleration/deceleration smoothing, tree-trunk collision and camera obstruction checks against trunks and canopy batches. Grounded jump state now works across varied terrain heights.
- Replaced save serialization of a live Three.js creature object (circular data) with explicit saved fields and a creature index. Collected pickups are recorded and restored.
- Corrected knife hit checks to require the hostile creature to be in front of the player; knockback now moves away from the player.
- Lowered the base plane below sea level, blended the east edge of terrain into water, put a supported narrow beach on top, and capped player travel at the beach because swimming is not implemented.
- Added terrain-aligned pickups/rocks/grass, material textures, instanced grass/flowers/canopies, canopy variation, facial cues and pivot-based limb motion.
- JavaScript syntax parsing passes. No browser execution, post-change screenshot, FPS measurement or GitHub publish is claimed. The workspace has no rigged source models, and Blender is not installed, so the requested production-quality hero/creature replacement cannot be built from an existing asset pipeline here.

## Corrected work order

1. Run the local source in a browser and capture wide, medium and close views plus movement/save interactions. Compare these images against the already captured public baseline and record defects.
2. Replace character placeholders with original rigged hero assets and proper idle/walk/run/jump/interact clips; verify foot contact and camera framing.
3. Replace creature placeholders with distinct original rigged models, creature-specific locomotion and behavior; capture and inspect them at player distance.
4. Refine the forest floor, trees, beach and water from wide-to-close views; check intersections and measured frame time after each pass.
5. Add lighting/weather/audio/cinematic and remaining survival systems only after their assets and gameplay behavior are integrated and verified.
6. Publish the verified local changes to GitHub Pages, then hard-reload the public URL and confirm the deployed revision matches the inspected source.

## Limits

This workspace contains no production character/creature model library or authored rig files. Procedural material and collision fixes improve the prototype but cannot deliver Palworld-level characters, creature animation or finished world art by themselves. The modified local build needs a real browser run and visual refinement pass before its quality can be reassessed.

