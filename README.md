# Genius Skies

A low-poly flight game in the browser: colossal world wonders, monuments to great minds, six aircraft, and an uninvited starship.

Play: https://bfreak-art.github.io/genius-skies/

- `index.html` is the whole game (the only file that changes for normal updates).
- `sw.js` keeps a copy on the phone for instant, offline launches. Bump `VERSION` only when `three.min.js` or the icons change.
- `three.min.js` is three.js r128 (MIT licence).
- `ROADMAP.md` lists the improvement phases: what is done and what comes next.

Inside `index.html`:
- `GRAPHICS` holds the quality levels, sun shadows, sky reflections and the architecture materials (masonry joints, rooms behind windows).
- `ARCHITECTURE SYSTEM` holds the modelling toolkit. Every triangle belongs to a breakable block, and far structures swap to plain boxes.
- `TOWNS` holds the wave-function-collapse street plans and the regional building styles.
