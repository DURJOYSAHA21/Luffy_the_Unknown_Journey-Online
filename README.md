# Luffy: The Unknown Journey

*One morning a boy named Luffy wakes up, sits down at his game console, presses
START, and gets pulled into the World of Chaos. A collapsing fortress, a dark
labyrinth, a sea storm, an island of monsters and a burning volcano stand
between him and home, and on top of the volcano waits the Chaos King. When he
finally wins, he's back on his beanbag. Was it all a dream?*

**▶ [Play in your browser](https://durjoysaha21.github.io/Luffy_the_Unknown_Journey-Online/play/)**
(no install needed; works in Chrome, Edge and Firefox on a computer with a keyboard)

A 2D story adventure written in **C++ with OpenGL and freeglut** for our Computer
Graphics course (8th semester): a title screen, an animated opening in Luffy's
bedroom, five levels with five different kinds of gameplay, a chapter card
before each one, one set of lives for the whole journey, a final boss, sound
effects, and an ending back home. It runs in the browser through WebAssembly.

Everything on screen is drawn with OpenGL shapes and every sound is generated in
code: no images, sprites, sound files or game engine.

> Fan project: the hero is a tribute to Luffy from *One Piece* (Eiichiro Oda).
> Not affiliated with or endorsed by the creators of One Piece.

![Title screen](screenshots/00-title.png)

## The journey

| | Scene | What happens | Made by |
|---|---|---|---|
| | **Title screen** | LUFFY: THE UNKNOWN JOURNEY, press SPACE to start | **Durjoy Saha** |
| 0 | **Prologue** (cutscene) | Luffy wakes up, presses START on his console and is pulled through a portal | **Durjoy Saha** |
| 1 | **The Dungeon** | Open 5 locked doors, each a different puzzle. Taking the key sets off an **earthquake**: dodge the falling rocks to the exit | **Durjoy Saha** |
| 2 | **The Star Labyrinth** | A **dark maze lit only by Luffy's torch**. Collect stars, avoid the guardians, open the treasure box, then **escape before the labyrinth collapses** | Rifat |
| 3 | **Breaking the Blockade** | Steer past enemy ships to the island while a **storm** rolls in and the ships fire **cannonballs** | Fahim |
| 4 | **The River of Monsters** | A **side-scrolling platformer**: run along the riverbank to the flag, jump the gaps, stomp the monsters, hit **?** blocks for coins, ride a floating log, dodge leaping fish; a checkpoint half way | Soriya |
| 5 | **The Volcano Showdown** | Defeat the Chaos Crew among **erupting lava bombs**, then the **Chaos King** rises from the lava | Keya |
| 6 | **Epilogue** (cutscene) | Back in the bedroom: GAME OVER… or is it? A golden star lies on the floor, and a horned river monster waves from the window. THE END + credits | **Durjoy Saha** |

The levels were made by the team. The story, the story mode (title screen,
cutscenes, chapter cards, lives), the level upgrades and the boss were added
by Durjoy Saha.

| Morning in the bedroom | Pulled into the game |
|---|---|
| ![Bedroom](screenshots/0a-bedroom.png) | ![Portal](screenshots/0b-portal.png) |
| **Chapter card** | **Dungeon: the earthquake** |
| ![Chapter card](screenshots/0d-chapter-3-card.png) | ![Earthquake](screenshots/1b-earthquake.png) |
| **Labyrinth: torch light, collapsing** | **Blockade: the storm** |
| ![Maze](screenshots/2-maze.png) | ![Sea](screenshots/3-sea.png) |
| **River: the side-scrolling run** | **The volcano** |
| ![River](screenshots/4-river.png) | ![Volcano](screenshots/5-volcano.png) |
| **The Chaos King** | **Back home** |
| ![Chaos King](screenshots/5b-chaos-king.png) | ![Ending](screenshots/6-ending-star.png) |

## Lives

One counter for the whole journey: **5 hearts**, shown at the top of every
level. The screen flashes red and shakes when a heart is lost:

| Level | Costs a heart |
|---|---|
| Dungeon | a spike ball, a falling rock |
| Labyrinth | a guardian (back to the start), or the collapse timer running out |
| Blockade | crashing into a ship, a cannonball |
| River | falling into the river; monsters and fish, once the 3-bar health is empty |
| Volcano | HP reaching 0 (fire, lava, falling, lava bombs, fireballs, the boss) |

At 0 hearts it's **Game Over**: press **R** to try the same chapter again with 5
hearts.

| Game Over | Victory |
|---|---|
| ![Game over](screenshots/game-over.png) | ![Victory](screenshots/victory.png) |

## Level 1: The Dungeon (Durjoy Saha)

A side-scrolling level, 4000 units wide, with a camera that follows the
player. It has a day/night cycle (moving sun, moon and clouds), rain, torches
and spinning gears. Five doors block the way:

| Door | Puzzle |
|---|---|
| 1 | Carry the two crates (**E** to pick up / put down) onto the two red pressure plates |
| 2 | A panel shows 4 random symbols like `( ) % !`. Each one is a Shift+number key (`!` = 1 … `)` = 0), so type the 4 digits and press **Enter**. The code is different every game |
| 3 | Pull the lever to ride the lift up and over the wall |
| 4 | Four levers must be pulled in the right order; a hint is painted on the wall |
| 5 | Stand on the launch pad and press **E**: it throws Luffy up to the key, which he grabs. Dodge two swinging spike balls, then press **E** at the last door |

Taking the key sets off an earthquake: rocks fall from the ceiling, and a
growing shadow on the floor shows where each one will land.

![Level 1: the dungeon](screenshots/1-dungeon.png)

## Controls

Click the game first so it gets the keyboard.

Every level uses the same keys:

| Action | Keys |
|---|---|
| Move | **Arrow keys** or **W/A/S/D** (hold to keep moving) |
| Jump | **Space** (in the river and the volcano **W** / **Up** jump too) |
| Action | **E**: dungeon crates, levers and launch pad · labyrinth treasure box |
| Attack | **J** sword (left) · **K** knife (right), volcano only |
| Try again | **R** (after a boat crash, or on the Game Over screen) |
| Continue / skip | **Space** or **Enter** |
| Sound | **M** on/off |

Level extras: the dungeon's door code is typed with the number keys + **Enter**;
the labyrinth's password is typed, then **Enter** (hint: it's the level's name,
THE STAR ...). Letters work with Caps Lock on. The old keys (**H** launch pad, **B** treasure box) still work.

To stop playing, just close the tab.

## Computer graphics techniques used

- **Primitives:** points, lines, triangles, quads, polygons, triangle fans and strips
- **Circles, arcs and stars** from trigonometry: clouds, sun, moon, gears, coins, hearts, the golden star
- **2D transformations:** `glTranslatef` / `glRotatef` / `glScalef` / `glPushMatrix`, including reusing one hero model at any size and angle and **mirroring** it (a negative y scale) for the maze's upside-down coordinates
- **Hierarchical modelling:** the Chaos King's arms swing around his shoulders inside his own transform
- **Radial light mask:** the labyrinth's darkness is two triangle strips with per-vertex alpha, leaving a flickering circle of torch light around Luffy
- **Alpha blending:** fog, glows, fades in and out of white, the red hurt flash, smoke and rain
- **Colour interpolation:** gradient skies from per-vertex colours (title screen, volcano)
- **Particle systems:** sparks, dust, explosions and rising embers, each with velocity, gravity and fading
- **Screen shake** by moving the viewport a few pixels per frame
- **Projectile physics:** cannonballs, lava bombs on arcs, fireballs aimed at the player
- **DDA line drawing** and **Cohen–Sutherland line clipping**, implemented by hand in the labyrinth
- **Scrolling camera** over a 4000-unit world in level 1
- **Bitmap font:** one bold font drawn as pixel quads at whole-pixel sizes, with a drop shadow, centred by its real pixel width so it fits every window size
- **Sound synthesis:** square, sine and triangle waves and noise written into WAV buffers in memory (played with Web Audio in the browser, `PlaySound` on Windows)
- **Animation** driven by a 60 fps timer loop; time-based cutscene timelines

## How it runs in the browser

The game is plain C++ with old-style OpenGL (`glBegin` / `glEnd`) and GLUT. It
is compiled to **WebAssembly** with [Emscripten](https://emscripten.org), using
its legacy OpenGL emulation. A few things needed their own browser versions:
text is drawn with a bold bitmap font generated from DejaVu Sans Bold (the browser's GLUT has no fonts), sounds
play through Web Audio, and colours are sent with every vertex so gradients
render correctly. The whole game is about 350 KB (`play/index.html`,
`index.js`, `index.wasm`).

## Bugs fixed from the course version

1. **Level 1:** lives went negative with no Game Over
2. **Volcano:** defeating every enemy did nothing, so the game could never be won
3. **Volcano:** two enemies were invisible but still hurt you (wrong draw function after merging)
4. **Blockade:** after a crash the boat could still sail to the island and skip the level
5. **Labyrinth:** the wrong-password message gave the answer away
6. The window could open partly off-screen
7. **Labyrinth:** the maze showed the *boat* level's score (always 0) instead of its own
8. **Volcano:** birds flew through the control text
9. **Level 1:** the door-2 code wrote one byte past the end of its array
10. **River:** the checks used level 1's player position, so monsters, coins and the middle platform never reacted

## Latest update

- **Readable text:** one bold, crisp font with a shadow behind bright text
- **Boat level:** a crash followed by R no longer crashes again at once (losing a heart each time); every restart starts with 2 safe seconds
- **Level 4 is a real platformer:** a side-scrolling riverbank with gaps, stompable monsters, ? blocks, a floating log, leaping fish, a checkpoint and a goal flag
- **The same keys in every level:** arrows or W/A/S/D move, Space jumps, E is the action key
- **Labyrinth password matches the level's name:** the hint now says *THE STAR ...?*, and `labyrinth` (or `The Star Labyrinth`) opens the box; the old `maze` still works
- **Ending:** a horned monster from the river taps on the bedroom window and waves, so Luffy knows it was all real
- **Credits:** THE END card lists Durjoy Saha's work on the game, and the original level authors

## Team

| Member | Part |
|---|---|
| **Durjoy Saha** | Level 1 (dungeon), story, story mode and upgrades |
| Rifat | Level 2 (labyrinth) |
| Fahim | Level 3 (blockade) |
| Soriya | Level 4 (river) |
| Keya | Level 5 (volcano) |

This repository contains only the playable build. The source code is private.

© 2026 Durjoy Saha and team. All rights reserved. See [LICENSE](LICENSE).
