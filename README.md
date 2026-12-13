# Vibe-coded Minecraft clone

## Prompt

```text
Build a complete, self-contained browser voxel game in a single file named `index.html` at the repository root. It must run by opening the file directly through `file://` in a modern desktop browser, with no build step, no external libraries or frameworks, no CDNs, no image or audio assets, and no network requests. Put all CSS and JavaScript inline in the HTML file and keep the JavaScript inside an IIFE. Generate every texture and sound procedurally at runtime.

CORE WORLD
- Use a fullscreen WebGL1 canvas. If WebGL is unavailable, show a clear error in the start panel instead of crashing.
- Generate a 160 x 160 x 64 block world split into 10 x 10 chunks of 16 x 16 columns, using deterministic value-noise/fbm terrain with seed 1337.
- Include rolling hills, mountains, beaches, a sea level around y=20, and water-filled low areas.
- Block types: air, grass, dirt, stone, cobblestone, sand, log, leaves, planks, glass, brick, water, and bedrock.
- Generate trees with logs and leaf canopies, including canopies that cross chunk borders.
- Build an indexed procedural texture atlas on an offscreen canvas, using pixel-art-style textures with no external images.
- Mesh chunks as visible faces only, with ambient occlusion and separate opaque/transparent geometry for water and glass. Use WebGL1 with 32-bit index support when available and a 16-bit fallback.
- Add distance fog and a procedural sky. The original daytime look should be a bright blue sky with a visible sun.

PLAYER AND CONTROLS
- First-person mouse look using pointer lock. Clicking the Play/Resume button or the start background captures the mouse.
- Player collision and gravity with a 0.3 block half-width, 1.8 block height, and 1.62 eye height. Include jumping, sprinting (Shift), swimming with buoyancy, fly mode, respawn, and void death.
- Controls: WASD move, mouse look and break/place, Space jump or swim up, Shift sprint or fly down, left click break or swing/shoot the drawn weapon, right click place, middle click pick block, 1-9 or mouse wheel select a hotbar slot, V draw or sheathe the sword, B draw or sheathe the bow, F toggle flying, R respawn, M mute audio, Esc pause.
- Use a 6.5-block raycast for block targeting. Draw a selection outline. Prevent placing blocks inside the player. Add particles when blocks break.
- Hotbar: 9 slots, default grass, dirt, stone, cobblestone, sand, log, planks, leaves, glass. Generate canvas icons for each slot, show slot numbers and a selected highlight, and show a fading block-name notification when the selection changes or a block is picked.
- HUD: FPS, movement mode, XYZ position, current target block, in-game clock with DAY/NIGHT indicator, a zombie count, and a short controls hint.
- Add a crosshair, subtle vignette, and a blue water overlay while the camera is underwater.

AUDIO
- Use only WebAudio synthesis: noise buffers, oscillators, filters, envelopes, stereo panning, and a master compressor. No audio files.
- Initialize or resume audio on the first user gesture. Keep audio optional and safely disabled if WebAudio is unavailable.
- Add distinct synthesized sounds for:
  - Breaking and placing grass, dirt, sand, stone, wood, leaves, and glass.
  - Footsteps, jumping, and speed-sensitive landing.
  - Entering water, leaving water, and repeated swimming strokes.
  - Toggle flying on/off.
  - Hotbar selection, block picking, and menu clicks.
  - Distant zombie groans, zombie attacks, sword hits, and a sizzling vaporize effect.
- Add a quiet looping procedural ambient wind bed.
- Muffle all audio with a low-pass filter when the camera is underwater.
- Throttle footsteps and swimming so they cannot spam overlapping voices.
- Start muted only when the player presses M; show a short “Sound: ON/OFF” notification.

DAY / NIGHT CYCLE
- Add a 20-minute repeating cycle: exactly 10 minutes of daytime and 10 minutes of nighttime. Start in mid-morning so the initial view is bright.
- Move a sun and a moon across the sky. Render a sun disc, moon disc, and procedural stars at night.
- Blend sky zenith, horizon, ground, fog, sunlight, and world lighting through sunrise, day, sunset, and night. Use warm orange/purple twilight colors near the horizon.
- At night, darken and cool the terrain lighting while keeping the world visible. Dim underwater fog at night as well.
- Advance time only while the game is actively being played (pointer locked); freeze it while the menu is open.
- Show the in-game 24-hour clock and DAY/NIGHT status in the HUD.
- Use a warm-tinted selection outline at night so it remains visible.

SWORD
- Add a golden-hilted sword item that spawns on the terrain surface near the player's initial spawn, preferring dry, open ground in front of the player.
- Render the sword in the world as a bobbing, camera-facing sprite with a soft golden glow so it is easy to spot, including at night.
- Let the player pick the sword up automatically by walking close to it. Show a “Picked up: Sword” notification and play a synthesized pickup chime.
- Add a dedicated weapon slot beside the hotbar. It starts empty, then shows the sword icon and a bright equipped border after pickup.
- Draw the sword in first person when equipped. Press V to draw or sheathe it, with a matching HUD status and notification.
- Left click swings the drawn sword with a short animation and a synthesized whoosh while keeping normal block breaking behavior.
- While the sword is unclaimed, the HUD reports its distance and approximate direction so it is easy to find.
- Store the sword's owned/equipped state and the unclaimed pickup position in saves. Old saves without sword data should spawn a fresh pickup near the loaded player.

BOW
- Add a bow weapon beside the sword in a second weapon slot. The bow is owned from the start and can be drawn or sheathed with B.
- Show a pixel-art bow in first person and in the weapon slot, with an arrow counter and an empty-quiver warning.
- Left click fires procedural arrows that arc with gravity, collide with terrain, and damage or vaporize zombies on hit. Arrows also make a bow twang and an impact sound.
- Refill the quiver to exactly 70 arrows at every nightfall, announce the refill, and keep the count through save/load. Old saves without bow data default to a full quiver.

ZOMBIES
- Add Minecraft-style zombies that spawn only at night, on dry surface terrain near the player, avoiding water, trees, and the air above the surface.
- Give them a pixel-art green-skinned billboard sprite with a teal tattered shirt and dark blue trousers. Make them shamble toward the player, step up single blocks, follow terrain with gravity and collision, and keep a little spacing so they do not stack.
- Play occasional distance-attenuated, stereo-panned groans and a softer attack sound when one reaches the player. Zombies do not use a player health bar; they crowd and menace instead.
- Cap the nightly population, spawn them gradually, and despawn any that wander too far away.
- When the sun rises and clears the horizon, make every zombie vaporize: shrink, emit rising smoke puffs, hiss, and disappear.
- Let a drawn sword hit zombies in front of the player, taking two hits to vaporize one, with hit and death sounds and a smoke burst.
- Show the current zombie count in the HUD and announce nightfall and sunrise with a notification. Zombies are transient and are not stored in saves.

SAVE / LOAD
- Add “Save World” and “Load World” buttons to the start/pause menu, plus a status line for success and error messages.
- Store saves in `localStorage` under the key `minecraft.world.v1`.
- Serialize the entire block map with run-length encoding, then base64. Store player position, yaw, pitch, fly state, hotbar contents, selected slot, time of day, sword state, the unclaimed sword position, and a timestamp.
- Loading must validate the save, restore the block map, rebuild all chunk meshes, restore player state, the hotbar, and the sword, and show the loaded time. Old saves without a time field should default to morning, and old saves without sword data should spawn a fresh pickup.
- Enable Load only when a save exists and both buttons only after world generation finishes. Handle quota errors, unavailable storage, malformed JSON, and incompatible world sizes gracefully without breaking the game.
- Saves must persist across a full page reload.

UI AND PRESENTATION
- Start/pause overlay with a large Minecraft-style green title, a Play/Resume button, Save World/Load World buttons, a status line, a two-column controls list, and a seed/world information line.
- Use a dark translucent panel, subtle blur, and green/stone-themed buttons. Keep the interface readable at 1280 x 720 and on smaller desktop windows.
- Show sword and bow weapon slots with V and B key hints and ammo beside the hotbar, and a first-person weapon view when either is drawn.
- Show “Generating world…” until generation and meshing are complete, then enable Play.
- Keep the game responsive and smooth, targeting roughly 60 FPS in a normal desktop browser.

ACCEPTANCE CRITERIA
- The repository only needs `index.html` to run; opening it directly must work without network access.
- No console errors or uncaught page errors during load, play, save, load, audio initialization, the day/night transition, sword pickup, zombie spawning, or zombie vaporization.
- Movement, collision, swimming, flying, respawn, breaking, placing, picking, hotbar selection, particles, and the HUD all work.
- The sword visibly spawns on the surface, can be picked up, appears in the weapon slot, can be drawn or sheathed with V, swings on left click, can vaporize zombies, and persists through save/load.
- The bow can be drawn or sheathed with B, fires arrows on left click, damages and vaporizes zombies, shows its ammo count, and refills to 70 arrows at each nightfall.
- Zombies appear only on dry surface terrain at night, shamble and groan, are capped in number, and all vaporize with smoke when daylight returns.
- Day and night visibly differ, the full cycle lasts 20 minutes, and the clock advances while playing.
- Save/load round-trips the same block map and player state, and survives a page reload.
- Audio works after the first click, includes all listed effects including sword pickup, sword swing, zombie groans, and vaporization, mutes with M, and is muffled underwater.
```
