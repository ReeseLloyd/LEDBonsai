# LEDBonsai Project

## Project Location
`~/Library/CloudStorage/Dropbox/05-Projects/Programming/LEDBonsai/`

## What This Is
LEDBonsai is a single-file, self-contained HTML application that generates procedural bonsai trees rendered as glowing LED dot-matrix displays. Trees are deterministic — any tree can be exactly reproduced from its seed and settings. No server, no build step, no dependencies, no installation required.

It is designed to run on desktop browsers, mobile (iPad/iPhone), and Raspberry Pi (Chromium kiosk mode).

---

## Repo Structure
```
ledbonsai.html   ← the application (always the current version)
README.md        ← documentation (always current, displayed on GitHub)
CLAUDE.md        ← this file
LICENSE          ← MIT
LEDBonsai-PiSETUP.md      ← Raspberry Pi 3B / HDMI kiosk guide
LEDBonsai-PiZero-SETUP.md ← Pi Zero 2 W offline Lite-mode kiosk guide
.gitignore
```

**Always read both `ledbonsai.html` and `README.md` before making any changes.**

There are no versioned files (e.g. `ledbonsai-v1_22.html`). Git history is the version history.

---

## Versioning Rules
- **Every change — including minor bug fixes — gets a new version number**
- Increment the minor version for all changes (e.g., `1.22` → `1.23`)
- Increment the major version only for significant structural rewrites
- Update the `<title>` tag in `ledbonsai.html` to reflect the new version
- Add an entry to the version history table in `README.md` describing what changed
- Version history entries should be concise (one line), e.g.:
  `| **1.23** | Fixed screensaver timer not resetting after manual generation |`
- For milestone versions, create a git tag: `git tag v1.23 && git push --tags`

---

## Tech Stack Constraints
- **Vanilla HTML, CSS, and JavaScript only** — no frameworks, no libraries, no CDNs
- Everything must live in a single `.html` file — do not split into multiple files
- No npm, no build process, no transpilation
- No external dependencies of any kind (not even Google Fonts or icon libraries)
- Must work when opened directly as a local file (`file://`) with no server

---

## Architecture

### Tree System
- `Tree` is the base class. All tree types extend it.
- Tree types are registered in `TREE_REGISTRY` — adding a new type only requires a new subclass and one entry there. The picker, randomize rotation and pin labels derive from it. `id` is the `type` URL parameter: never renumber or reuse one.
- Each subclass can optionally override `rootYOffset()` to request extra vertical canvas space (used by Cascade).
- Current types: Classic, Fibonacci, Offset Fibonacci, Random Fibonacci, Literati (disabled), Cascade, Cloud Pads, Windswept.
- `StyledTree` is the base for types composed as a whole silhouette (Cascade, Cloud Pads, Windswept). Its foliage helpers use the same RNG calls for every palette and fruit setting; prefer it for new styles. `drawWood()` gives solid tapered limbs, `drawRoots()` the base, and `drawPuffs()` rounded foliage with its own light and shadow.
- `thickenBranch()` adds wood around the trunk and first limbs of the branching types. It has its own random stream and only fills empty cells (`Grid.setFiller()`), so a seed's branches and foliage are the same with or without it. Keep it that way.
- Each registry entry's `amount`, `solid` and `wood` are its typical `measureTree()` mean and standard deviation (`wood` measured on a leafless palette). Re-measure them if the type's drawing code, `measureTree()` or `randomStructure()` changes, or discovery will misjudge that type. `rating` is its average human rating and sets how often `discoveryType()` picks it.

### Palette System
- Palettes are defined as entries in `COLOR_PALETTES`. `PALETTE_LIST` (picker, randomize rotation, pin labels) derives from it.
- Each palette defines bark colors, leaf colors, fruit/blossom colors, and optionally a `bare` flag (no foliage).
- `ramp` (optional) gives bottom-to-top color stops for leaf shading; otherwise leaf colors are used darkest to lightest.
- Leaf shading (`buildLeafShader`) recolors foliage by position after a silent first pass. It must never consume seeded RNG calls, so tree shape is identical in every mode.
- `drawPuffs()` records each cloud in `grid.masses`; clustered and lit shading use those when present, and otherwise group foliage with `findFoliageMasses()`.
- Wood shading (`buildWoodShader`) lights the trunk and branches the same way, in every mode. `shadeGrid()` attaches both shaders from one silent first pass; use it wherever a tree is drawn for display.
- The Monochrome palette is a special case with a color picker and presets.

### Random Trees
- `randomStructure(treeType, randInt)` picks the structure settings for Randomize All, discovery and the tree of the day. Change random ranges there, then re-measure the registry figures.
- Discovery picks a type with `discoveryType()`, then keeps the best of a batch of that type by `discoveryScore()`. Scores only compare trees of the same type. `discoveryScore()` marks a tree down when foliage hides its pot (`potHidden()`), so score only grids drawn with the plain tray and no ground cover.
- `discoverTree()` returns `potColor: 'random'` unresolved, so `applyOptions()` doesn't fix the pot color for later trees.
- `skipToNextTree()` (full app) and `liteAdvance()` (lite) run auto-advance. Both must keep retrying after an error: these displays have no keyboard.

### Pots
- `drawBox()` draws the original tray; other shapes come from `Tree.POT_SHAPES` via `drawShapedPot()`. `drawGround()` runs after the tree and only fills empty cells. None of them use seeded RNG calls, so the pot never changes the tree.
- `matchPot()` turns `auto` into a real shape and ground cover at the last moment (`generate()`, `dailyOptions()`). Discovery passes `auto` through unresolved, like a random pot color.
- `lendPotControls()` remembers the viewer's pot settings while the tree of the day or an old link sets its own; `randomizeAll()` restores them.

### Seeded Randomness
- All randomness uses a seeded PRNG so the same seed + settings always produce the same tree.
- **Never use `Math.random()` directly inside tree generation code** — always use the seeded RNG.
- Breaking determinism is a critical bug.

### URL Parameter System
- After generation, all current settings are encoded as URL query parameters for sharing.
- **Every new user-facing setting must also be added as a URL parameter** so shared links remain complete.
- Existing parameters: `seed`, `type`, `layers`, `len`, `angle`, `leaf`, `palette`, `shade`, `mono`, `potcolor`, `potsize`, `potshape`, `ground`, `glow`, `fruit`, `unlit`, `canbg`, `screensaver`, `ssinterval`, `focus`, `discover`, `discoverbatch`, `hidectrl`, `lite`, `liteanim`, `daily`.

### Display (`TreeCanvas`)
- The main app draws on one `<canvas>`. `TreeCanvas.show()` displays a grid; `touch(x, y)` repaints one changed LED on the next frame; `setZoom()` redraws at the on-screen scale so dots stay sharp.
- It reproduces browser text rendering on purpose: the font's dot glyph over two blurred copies, painted row by row. Partial and full repaints must give the same pixels.
- `align()` keeps the bitmap on whole screen pixels. Call `setZoom()` after changing the display's transform, or the tree softens.
- PNG and SVG export read the displayed grid through `exportRows()`, not the canvas.
- Lite mode has its own renderer and doesn't use `TreeCanvas`.

### Lite Mode (`?lite=1`)
- A separate, cheaper canvas renderer for low-power displays (Pi Zero 2 W, 720×720). Same file, same tree classes, same seeds — only rendering and scheduling differ.
- Branches live in `LEDBonsai`: `initLite`, `renderLite`, `liteDraw`, `liteAnimate`, `layerLimit`, and `lite` checks in `generate()`, `discoverTree()`, `scheduleNextTree()`, `loadFromUrl()`, `buildShareUrl()`. Tuning constants are the `LITE_*` block.
- Keep generation code free of lite-specific behavior; do not fork the file.

### Tree of the Day (`?daily=1`)
- `dailyOptions(date)` derives a whole tree from the calendar date. No `Math.random()`, viewer settings or locale-dependent ordering in it.
- Adding or reordering tree types, palettes, shade modes or pots, or changing scoring, changes which tree each date gives. That's acceptable, but mention it in the version history.

### Pin System
- Pins are saved to `localStorage` under the key `ledbonsai_pins`, capped at 50 entries.
- Pins store all settings needed to fully restore a tree.

### Memory Safety
- Before generating, `safeLayerCount()` estimates LED draws and clamps `Layers` if they exceed `DOT_BUDGET` (`LITE_DOT_BUDGET` in lite mode).
- The limit must depend only on settings carried in the share URL, or links stop reproducing the same tree.

---

## Design Principles
1. **Determinism is sacred** — same seed + settings must always produce the identical tree.
2. **Self-contained** — the file must work with no internet connection and no server.
3. **No regressions** — changes must not break existing seeds, share URLs, or saved pins.
4. **Cross-platform** — test mentally against desktop Chrome/Firefox, iPad Safari, and Raspberry Pi Chromium.
5. **Memory awareness** — Fibonacci trees at high layer counts with Unlit Panel are the stress case.
6. **Minimal UI chrome** — the tree is the focus; controls are secondary.

---

## How to Add Common Things

### New Tree Type
1. Write a new class that extends `Tree`
2. Implement `generate()` and any required helper methods
3. Override `rootYOffset()` if the type needs extra vertical space
4. Add one entry to `TREE_REGISTRY` with the next unused `id`, a `rating` (3 if unrated) and measured `amount`, `solid` and `wood` (`disabled: true` keeps it out of the picker and rotation)
5. Add a cost estimate in `estimateTreeMetrics()` if it doesn't branch like Classic or Fibonacci
6. Document it in `README.md` under Tree Types

### New Color Palette
1. Add a new entry to `COLOR_PALETTES` with bark, leaf, and fruit colors (picker and randomize rotation follow)
2. Always include `fruit`, even at a tiny chance, so tree shape stays the same across palettes
3. Document it in `README.md` under Color Palettes

### New User Setting
1. Add the HTML control in the sidebar
2. Wire up the JS handler
3. Add a URL parameter for it (read on load, write after generation)
4. Include it in the pin save/restore logic if it should persist with pins
5. Document it in `README.md` under Controls

---

## What NOT to Do
- Do not use `Math.random()` in tree generation — use the seeded RNG
- Do not introduce any external dependency, CDN link, or import
- Do not split the code into multiple files
- Do not create versioned files (e.g. `ledbonsai-v1_23.html`) — edit `ledbonsai.html` directly
- Do not add a new setting without also adding its URL parameter
- Do not remove or rename existing URL parameters (breaks shared links)
- Do not change the behavior of existing seeds without a clear reason — it breaks saved pins and shared URLs

---

## Testing
Open `ledbonsai.html` directly in a browser (`File > Open` or drag onto browser). No build step needed.

Key things to verify after any change:
- A tree generates on load without errors
- The browser console is clean (no JS errors)
- Share URL round-trips correctly (copy URL, open in new tab, same tree appears)
- Existing seeds still produce the same trees

---

## Git & GitHub
- Remote: https://github.com/ReeseLloyd/LEDBonsai.git
- Branch: `main`
- After completing changes, commit and push:
  ```
  git add ledbonsai.html README.md
  git commit -m "v1.XX: short description of what changed"
  git push
  ```
- Commit messages should describe the functional change, not the mechanism
  (e.g., "v1.23: Fix screensaver timer reset" not "v1.23: Set timerStart = null in resetTimer()")
- For milestone versions, also tag and push the tag:
  ```
  git tag v1.XX
  git push --tags
  ```
