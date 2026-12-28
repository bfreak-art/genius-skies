# Genius Skies — improvement roadmap

These phases came from studying AI-built flight games (including the Top Gun–style demo with its 12 techniques) and the needs of this game. Work through them one at a time: say "execute phase N" in any chat, and the work continues from this file.

Decisions taken so far:
- **Look:** upgraded golden hour. Keep the warm pastel world, and add real shadows, textures and detailed shapes. It must still run smoothly on phones.
- **3D models:** built in code, not downloaded. The workspace can't reach model sites, and code-built models stay small and breakable.
- **Server:** not chosen yet. Only Phase 6 needs one.

## Phase 0 — New engine
- ✅ (done in Phase 1) Physically based materials, sky reflections from a PMREM environment, sun shadows that follow the camera.
- ✅ (done in Phase 1) Graphics quality: Low/Medium/High in the pause menu. Auto picks Medium on phones and High on desktop, then steps down if the frame rate drops below 40 fps.
- ⬜ Move from three.js r128 to a current release, with WebGPU where the browser supports it and WebGL 2 everywhere else.
- ⬜ Split `index.html` into modules with a small build step, so later phases are easier to change.

## Phase 1 — Real architecture ✅ (December 2026)
- **Toolkit.** The architecture toolkit (search `ARCHITECTURE SYSTEM` in `index.html`) has chamfered boxes, arches and niches, lathes, parametric surfaces, lattice bars, roofs, slabs and weathered rocks.
- **Destruction.** Every triangle belongs to one breakable block, so a block that breaks takes exactly its own stonework with it. Far away, each structure swaps to plain boxes.
- **Materials.** The shader draws masonry joints, and windows show rooms behind them (interior mapping).
- **Wonders.** Every wonder was rebuilt in detail:
  - Eiffel lattice and base arches
  - Colosseum: 36 bays, four orders, the ruined side, cavea and hypogeum
  - Taj Mahal: iwans, onion dome, chhatris, minarets, charbagh garden
  - St Basil's: eight patterned onion domes
  - Arc de Triomphe and the Étoile
  - Big Ben with clock dials
  - Golden Gate: truss deck and suspenders
  - Statue of Liberty and its star fort
  - Sphinx and the Giza pyramids
  - Chichén Itzá
  - Stonehenge
  - Moai
  - Christ the Redeemer
- **Towns.** Street plans are grown with wave function collapse, in four regional styles: Paris, Rome, London and Agra. Neo City is rebuilt as a glass downtown with a twisting supertall.
- **Statues.** Bronze statues are smoother and stand on moulded pedestals.

## Brand restyle ✅ (December 2026)
- The interface follows the Sculptor of Human Minds brand: Night ground, Panel windows, Bone pill buttons, Ember for the main action, Azure for support, Marcellus and Jost, Phosphor line icons.
- The world is a clear late afternoon in real colours: a blue sky paling to Bone at the horizon, an Ember-tinted sun, natural grass, stone, sea and snow.
- The aircraft wear brand liveries. The F-14 stays military grey.

## Phase 2 — Terrain
- ⬜ Hydraulic erosion for believable valleys and ridges.
- ⬜ Geometry clipmaps (rings of detail around the plane) for a bigger world.
- ⬜ Texture splatting: grass, rock, sand and snow blended by height and slope.
- ⬜ Roads and rivers linking the towns and wonders.

## Phase 3 — Sky and light
- ⬜ A physically based sky (Rayleigh and Mie scattering) with a moving sun and a time-of-day option.
- ⬜ Image-based lighting refreshed from the live sky. Phase 1 lights the scene from a static sky.
- ⬜ Crepuscular rays (god rays), better clouds and fog layers.

## Phase 4 — Aircraft and jet effects
- ✅ Detailed code-built aircraft with moving control surfaces (December 2026). Each plane is modelled from the real aircraft's dimensions: the Classic is a Cessna 172, the Stunt Biplane a Pitts Special, the Arrow Jet a BAE Hawk, the Jumbo Twinjet a Boeing 777, plus the A380 and the F-14. Ailerons, elevators and rudders follow the stick, jet fans spin and the gear sits on the ground.
- ⬜ Wingtip vortices, shock diamonds in the afterburner exhaust, vapour cones near the speed of sound, heat haze.

## Phase 5 — Gameplay depth
- ⬜ Missions and challenges per wonder, a progression system, and better enemy behaviour.

## Phase 6 — Online (optional)
- ⬜ Leaderboards, ghost races and multiplayer. This phase needs a server decision first.
