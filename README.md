# LEDBonsai — Documentation
**Version 1.55**

LEDBonsai is a single-file, self-contained HTML application that generates procedural bonsai trees rendered as glowing LED dot-matrix displays. Trees are deterministic — any tree can be exactly reproduced from its seed and settings. No server, no dependencies, no installation required.

---

## Getting Started

Open `ledbonsai.html` in any modern web browser. A tree generates automatically on load. The button row offers:

- **Start** — generate a tree with the current settings.
- **Stop** — halt an in-progress animation.
- **🎲** (next to the seed field) — shuffle the seed and generate.
- **🎰** — randomize all settings (tree type, palette, shading, structure sliders, pot size, and seed) before generating.
- **🔭** — seed discovery: scan a batch of random trees and show the highest-scoring one (see [Seed Discovery](#seed-discovery)).
- **📅 Tree of the Day** — show today's tree (see [Tree of the Day](#tree-of-the-day)).
- **↺** — restore the default settings.

---

## Controls

### Tree Settings

| Control | Range | Default | Description |
|---|---|---|---|
| **Seed** | Any integer | Random | Determines the random sequence for the tree. The same seed always produces the same tree given identical settings. Leave blank to use a random seed each time. |
| **Tree Type** | — | Classic | Growth algorithm (see [Tree Types](#tree-types)). |
| **Color Palette** | — | Autumn | Visual color scheme for branches and foliage (see [Palettes](#color-palettes)). |
| **Leaf Shading** | — | Scattered | How the palette's leaf colors are placed on the tree (see [Leaf Shading](#leaf-shading)). |
| **Layers** | 3 – 15 | 10 | Number of branching iterations. Higher values produce larger, denser trees. See [Memory Safety](#memory-safety) for the limit on extreme settings. |
| **Branch Length** | 5 – 30 | 18 | Starting length of the trunk and primary branches in grid cells. Trunk thickness scales with it. |
| **Branch Angle** | 15° – 75° | 40° | Mean angle of branch divergence from the parent. Higher values produce wider, more spreading trees. |
| **Leaf Length** | 1 – 10 | 5 | Length of terminal leaf clusters. |

### Appearance

| Control | Description |
|---|---|
| **Glow intensity** | Varies the glow with foliage density and branch thickness. |
| **Show fruit** | Toggles fruit / flower clusters (berries, blossoms, cones, catkins, or snow depending on palette). |
| **Unlit panel** | Shows dimly visible unlit LED dots in the background, simulating a real LED matrix panel. Off by default. |
| **Canvas background** | Sets the background color behind the tree: Dark grey, Black (default), White, or Old parchment. |

### Pot

| Control | Range | Default | Description |
|---|---|---|---|
| **Pot Color** | — | Random | Color of the decorative pot. Matte and gloss finish options available. |
| **Pot Size** | 15 – 35 | 25 | Width of the pot in grid cells. Bowls and cascade pots come out narrower and slabs wider. |
| **Pot Shape** | — | Matched to tree | Tray, Bowl, Deep cascade or Stone slab. Matched picks one that suits the tree type: deep pots for Cascade, slabs often for Windswept. |
| **Ground Cover** | — | Random | Moss, gravel or bare soil around the trunk. |

### Animation

| Control | Range | Default | Description |
|---|---|---|---|
| **Animation Speed** | 1 – 100 | 50 | Controls how quickly dots appear during tree generation. Lower is slower; higher is faster. |

### Auto-Advance (Screensaver)

When enabled, LEDBonsai automatically generates a new random tree at a set interval — useful for running as an ambient display.

| Control | Range | Default | Description |
|---|---|---|---|
| **Auto-advance** | On/Off | Off | Enables screensaver mode. |
| **Interval** | 5 – 300 s | 60 s | Time in seconds between each new tree. |

### Seed Discovery

Seed discovery picks a tree type, silently generates a batch of random trees of that type, and shows the best one. Trees rate higher for plenty of solid foliage and lower if foliage hides the pot, a score fitted to 310 blind human ratings. Every type comes up, the better-liked ones up to about twice as often as the least liked.

| Control | Range | Default | Description |
|---|---|---|---|
| **🔭 button** | — | — | Scan a batch immediately and display the best tree found. Also bound to the **D** key in focus mode. |
| **Discover mode** | On/Off | Off | When auto-advance is on, each interval shows a freshly discovered best tree instead of a purely random one. Only visible while auto-advance is enabled. |
| **Candidates** | 5 – 50 | 20 | Number of trees scanned per discovery pass. Higher values search harder but take longer. |

### Tree of the Day

**📅 Tree of the Day** shows a tree chosen by today's date: type, palette, shading, shape and pot. Everyone running the same version sees the same tree on the same date, in the full app and in lite mode. It is the best of ten candidates drawn from the date, and it changes at midnight local time.

- To open on today's tree, bookmark `ledbonsai.html?daily=1`. An open page doesn't change by itself at midnight.
- The Share link describes the exact tree on screen, so it still shows that tree tomorrow.
- It relies on the device's clock, so an offline device without a battery-backed clock (such as a Raspberry Pi) may show another day's tree.
- A new version that adds tree types or palettes can change which tree a date gives. Share links and pins are not affected.

---

## Tree Types

Eight tree types are implemented. Seven are currently selectable; **Literati is disabled** in this build (it looks too sparse in the LED-dot medium). Its code is retained, commented out, and can be re-enabled later.

| Type | Description |
|---|---|
| **Classic** | Symmetric binary branching with slight random variation. Produces well-balanced, traditional bonsai silhouettes. |
| **Fibonacci** | Branch counts follow the Fibonacci sequence at each layer. Produces asymmetric, naturally irregular trees that tend to lean. |
| **Offset Fibonacci** | A main line that runs on through every fork, with side limbs leaving partway along on either side and never drooping far. Produces open trees with separate masses of foliage held above the pot. |
| **Random Fibonacci** | Fibonacci branching with fully randomized growth-point positions along each branch rather than strictly at the tips. Produces the most naturalistic and unpredictable results. |
| **Literati** *(disabled)* | Inspired by the formal Japanese *bunjin* (literati) bonsai style. A thin trunk meanders dramatically with each layer. Branching is suppressed in the lower half of the tree and sparse near the apex, concentrating foliage into a few expressive clusters at the top. Looks painterly and minimal compared to the denser types. |
| **Cascade** | Inspired by the *kengai* (cascade) bonsai style. The trunk rises from a pot set high in the composition, arcs over the rim and falls well below it, with clumps of trailing foliage stepping down both sides. Most seeds also carry a small crown above the pot to balance the fall. The side it falls on varies per seed. **Layers** sets the length and number of branches, **Branch Angle** how steeply it falls, and **Leaf Length** how deep and trailing the foliage is. |
| **Cloud Pads** | In the manner of a clipped garden pine: a tapering trunk with gripping roots and a few well-separated clouds of foliage, each a heap of rounded puffs on a flat base. Each seed is curved, leaning, a deeply bent "dragon" or twin-trunked, and anywhere from sparse to full. **Layers** sets the number of branches, **Branch Angle** how far they droop, and **Leaf Length** how deep the clouds are. |
| **Windswept** | The *fukinagashi* style: a rooted trunk bent by one steady wind. Every branch turns downwind into a plume of foliage, dense where it meets the wind and combed into strands behind, with bleached deadwood on the windward side and a few leaves blowing free. Each seed is leaning, crouched low, upright with flagged branches, or a pair of trunks; the wind direction varies too. **Layers** sets the number of branches, **Branch Angle** how hard the tree leans, and **Leaf Length** how far the foliage streams. |

All currently-enabled types are included in the **🎰 Randomize All** rotation.

### Architecture note

Tree types are implemented as subclasses of a common `Tree` base class. Each type can optionally declare a `rootYOffset()` to request additional vertical canvas space above the pot — used by Cascade to ensure room for the falling branches below. Adding a type only requires a new class and a one-line entry in `TREE_REGISTRY`; the picker, randomize rotation and pin labels follow from it. Palettes work the same way through `COLOR_PALETTES`.

---

## Color Palettes

All 26 palettes are included in the **🎰 Randomize All** rotation.

| Palette | Character |
|---|---|
| **Autumn** | Warm brown bark, green foliage with red berries |
| **Autumn Maple** | Rich copper bark with flaking texture; vivid red, orange, and gold leaves |
| **Birch** | Pale white bark with dark horizontal marks; fresh green foliage |
| **Bioluminescent** | Near-black trunk, deep teal to electric cyan leaves; glows intensely |
| **Aurora** | Cool blue-gray trunk; foliage shifting from green through cyan and blue to violet and magenta |
| **Cherry Blossom** | Warm brown bark; pink-to-white blossoms in dense clusters |
| **Deep-Sea Coral** | Dusty rose trunk; pink and orange coral over teal and deep blue |
| **Dusk** | Amber trunk; foliage in deep violet, coral and golden orange |
| **Ember** | Near-black trunk; leaves in smoldering dark red, orange and bright yellow |
| **Flowering Plum** | Near-black bark; deep burgundy to magenta foliage with pale blossoms |
| **Fog** | Fully desaturated cool grays; minimal and contemplative |
| **Ginkgo** | Furrowed gray bark; golden yellow fans with a hint of green |
| **Handheld Green** | Four olive greens, after early handheld game screens |
| **Jacaranda** | Mid-brown bark; lavender to violet foliage with green accents |
| **Juniper** | Rough furrowed bark; deep forest green foliage with blue-gray berries |
| **Midnight** | Deep navy-indigo trunk; foliage spanning dark teal through blue to icy near-white tips |
| **Sakura Night** | Dark bark; saturated hot-pink blossoms |
| **Spring** | Warm tan bark; fresh lime-green to yellow-white new growth with white blossoms |
| **Sumi Ink** | Ink-wash grays with rare vermilion seal marks |
| **Synthwave** | Purple trunk; violet, hot pink and sunset orange with cyan sparks |
| **Ukiyo-e** | Tan bark; Prussian blue to parchment foliage, after woodblock prints |
| **Weeping Willow** | Golden-tan bark; soft yellow-green foliage with catkins |
| **Winter (Bare)** | Dark bark, no foliage; heavy snow accumulation on branches |
| **Winter Spruce** | Dark bark; deep green needles tipped with snow-white highlights and cones |
| **Wisteria** | Warm brown bark; mixed green foliage and cascading lavender-purple blossoms |
| **Monochrome** | Single-color mode. Eight presets: Phosphor Green, Amber, Ice Blue, Cyan, Hot Pink, Red, White, Violet. Pick any custom color with the color picker. |

### Leaf Shading

Leaf Shading controls where a palette's leaf colors go. It works with every palette and never changes the tree's shape, only its foliage colors.

| Mode | Look |
|---|---|
| **Scattered** (default) | Every leaf LED takes a random palette color |
| **Gradient** | Colors run from the bottom of the canopy to the top |
| **Clustered** | Each foliage mass takes its own color |
| **Lit from above** | Foliage masses are bright on top and shadowed underneath |

**🎰 Randomize All** and seed discovery pick a mode at random. Links and pins made before v1.39 open as Scattered.

---

## Sharing & URLs

After each tree is generated, a shareable URL appears in the **Share** field. This URL encodes all current settings as query parameters. Anyone opening the URL will see the exact same tree.

Click the 📋 button to copy the URL to the clipboard.

**URL parameters:**

| Parameter | Description |
|---|---|
| `seed` | Tree seed integer |
| `type` | Tree type (0–7) |
| `layers` | Layer count |
| `len` | Branch length |
| `angle` | Branch angle |
| `leaf` | Leaf length |
| `palette` | Palette key (e.g. `dusk`, `ember`) |
| `shade` | Leaf shading (`scatter`, `gradient`, `cluster`, `lit`) |
| `mono` | Monochrome hex color (URL-encoded) |
| `potcolor` | Pot color key |
| `potsize` | Pot size |
| `potshape` | Pot shape (`tray`, `bowl`, `cascade`, `slab`, or `auto` to match the tree). Links with a seed but no `potshape` show a plain tray |
| `ground` | Ground cover (`none`, `moss`, `gravel`, or `auto` for random) |
| `glow` | Glow on/off (`1`/`0`) |
| `fruit` | Fruit on/off (`1`/`0`) |
| `unlit` | Unlit panel on/off (`1`/`0`) |
| `canbg` | Canvas background (`dark-grey`, `black`, `white`, `parchment`) |
| `screensaver` | Auto-advance on/off (`1`/`0`) |
| `ssinterval` | Screensaver interval in seconds |
| `focus` | Focus mode on/off (`1`/`0`) |
| `discover` | Discover mode on/off (`1`/`0`) |
| `discoverbatch` | Number of candidates scanned per discovery pass |
| `hidectrl` | Permanently hide focus-mode controls for kiosk use (`1`/`0`) |
| `daily` | Open on the tree of the day (`1`); overrides the other tree settings |
| `lite` | Lite mode on/off (`1`). Canvas-only ambient display for low-power devices (see [Lite Mode](#lite-mode-low-power-displays)) |
| `liteanim` | Lite mode only: replay the tree growing on the canvas (`1`) |

---

## Pinned Trees

The pin system lets you save trees you want to return to, stored locally in the browser.

- **☆ Pin Tree** (sidebar) — pins the currently displayed tree.
- **📌 Pins** (sidebar) — opens the pins drawer.
- **☆** button (focus mode, top-right) — pins the current tree without leaving focus mode; flashes gold to confirm.

The **pins drawer** shows all saved trees with their palette swatches, label, seed number, and save date. From the drawer you can **Load** any pin (restores all settings and regenerates) or **🗑** delete it.

Pins are stored in `localStorage` under the key `ledbonsai_pins`, capped at 50 entries. They persist across page reloads and browser restarts. See [Storage Notes](#storage-notes) for platform-specific details.

The drawer can be closed by clicking the ✕ button, clicking the overlay behind it, or swiping right on touch devices.

---

## Focus Mode

Focus mode hides the control sidebar and header, filling the entire screen with the tree. The tree is automatically scaled to fit the viewport using a `translate + scale` transform pinned to the top-left corner, ensuring accurate centering at any tree size or aspect ratio.

- **Enter/exit**: click the **⊡** button (top-right corner) or press **Escape** to exit.
- **In focus mode**, five buttons appear in the top-right corner (right to left):
  - **⊡** — exit focus mode
  - **⏸ / ▶** — pause/resume
  - **☆** — pin the current tree
  - **⏭** — skip to next tree (randomize and generate immediately)
  - **⛶** — enter/exit fullscreen (see below)

Focus mode also activates the **screensaver progress bar** — a thin glowing line along the bottom of the screen that depletes over the interval duration, showing time remaining until the next tree.

The focus-mode buttons fade out automatically after 3 seconds without mouse movement and reappear on the next move, keeping the display uncluttered. For a permanent kiosk where there is no mouse to reveal them, add `hidectrl=1` to the URL to keep the controls hidden at all times.

---

## Pause / Resume

The **⏸** button (visible in focus mode) pauses the current activity:

- **During animation** — freezes the dot-by-dot reveal mid-draw. Resume continues exactly where it left off.
- **During screensaver countdown** — freezes the countdown timer and the progress bar. Resume restores the remaining duration and picks up precisely where the bar stopped.

The button glows green while paused. **Spacebar** also toggles pause when in focus mode.

---

## Fullscreen

The **⛶** button (leftmost in the focus mode toolbar) requests true OS-level fullscreen, hiding the browser's address bar and system UI. The button icon changes to indicate the current state and glows accent green while fullscreen is active.

- Exiting focus mode (via the exit button or **Escape**) also exits fullscreen automatically.
- If the user exits fullscreen via the device's system back gesture, the button syncs to reflect the new state.
- The button is hidden automatically on browsers that don't support the Fullscreen API (e.g. iOS Safari).

---

## Zoom

The **−**, **+**, and **⟲** buttons (top-right of the display area, outside focus mode) adjust the zoom level from 10% to 200%. **Ctrl/Cmd + scroll wheel** also zooms.

---

## Export

Click **Export…** to save the current tree as a file.

| Format | Notes |
|---|---|
| **PNG** | Raster image. Choose from three background options: Panel (dark gray dot grid), Pure black, or Transparent. |
| **SVG** | Scalable vector file. Crisp at any size; preserves glow effects. Background is transparent. |

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| **Space** | Generate new tree (normal mode) · Toggle pause (focus mode) |
| **Enter** | Generate new tree (when not in a text input) |
| **N** | Skip to next tree — randomize and generate immediately (focus mode only) |
| **D** | Run seed discovery (focus mode only) |
| **Escape** | Exit focus mode |
| **Ctrl/Cmd + scroll** | Zoom in/out |

---

## Memory Safety

Each layer roughly doubles the number of LED draws, and the grow animation queues one step per draw. LEDBonsai estimates that count before generating and lowers **Layers** if it would exceed one million (the slider updates and a warning is logged to the browser console). Every combination the sliders allow currently fits, so this is a guard against extreme values. [Lite mode](#lite-mode-low-power-displays) uses a tighter limit of 120,000.

The limit depends only on settings stored in the share URL, so a link gives the same tree with or without animation. Dense trees draw more LEDs per tick, so they take no longer to grow than medium ones.

---

## Storage Notes

Pins are stored in `localStorage`, which behaves differently across platforms:

| Platform | Persistence |
|---|---|
| **Raspberry Pi (Chromium)** | Essentially permanent until browser data is manually cleared. Ideal for kiosk use. |
| **Desktop (Chrome / Firefox)** | Permanent until manually cleared. Very reliable. |
| **iPad / iPhone (Safari)** | Safari may clear `localStorage` for sites not visited in 7 days. To prevent this, **add the page to your Home Screen** as a web app — this gives it its own persistent storage context not subject to the 7-day purge. |
| **Private / Incognito** | No persistence — pins are lost when the window closes. |

---

## Running as a Display (Raspberry Pi / iPad)

LEDBonsai is designed to work well as an always-on ambient display.

**Recommended setup:**
1. Open the file in the browser.
2. Enable **Auto-advance** and set your preferred interval.
3. Enter **Focus mode** (**⊡**, top-right corner).
4. On Raspberry Pi, launch Chromium in kiosk mode to hide the browser UI. The URL parameters below enable focus mode and auto-advance and permanently hide the on-screen controls, so steps 2–3 happen automatically:
   ```
   chromium-browser --kiosk "file:///path/to/ledbonsai.html?focus=1&screensaver=1&discover=1&hidectrl=1"
   ```
   `discover=1` makes each new tree the best of a batch instead of a single random one. The pot color is random unless you add `potcolor`.
5. On iPad, add to Home Screen for full-screen display and persistent pin storage.

**Step-by-step Raspberry Pi guides:**
- [`LEDBonsai-PiZero-SETUP.md`](LEDBonsai-PiZero-SETUP.md): Raspberry Pi Zero 2 W with a 720×720 panel running [Lite mode](#lite-mode-low-power-displays), fully offline, with a read-only filesystem for unattended use.
- [`LEDBonsai-PiSETUP.md`](LEDBonsai-PiSETUP.md): Raspberry Pi 3B-class with an HDMI display and the full app, served from a web host.

The **⏸** button lets you freeze on a tree you like without leaving focus mode. **☆** pins it for later.

---

## Lite Mode (Low-Power Displays)

Add `lite=1` to the URL to run LEDBonsai as a canvas-only ambient display, built for small boards such as a Raspberry Pi Zero 2 W with a 720×720 panel:

```
ledbonsai.html?lite=1
```

- **Canvas renderer** — the tree is drawn on a single `<canvas>` at an integer pixel pitch (square LEDs) with a cheaper glow than the full app. Memory use is one bitmap, dots are pixel-exact, and the look doesn't depend on installed fonts.
- **Same trees** — generation is unchanged, so any seed and settings (including share URLs from the full app) draw the identical tree. Only the Layers value is clamped, to keep the estimated dot count under a generation-friendly limit.
- **Glow** — when *Vary glow by density* is on (default), a cheap bloom (downscaled copies blended back) replaces per-LED text shadows. It costs a few blits regardless of LED count.
- **Auto-advance + discovery** — lite mode implies unattended display: auto-advance defaults to 300 s, each new tree is the best of `discoverbatch` candidates (default 10), and the controls are hidden. Candidates too large to stay legible (below 4 px per LED) are penalized, and trees that fill more of the panel get a small bonus.
- **Opening tree** — with no `seed` in the URL, lite mode opens on a discovered tree; with a `seed`, it shows that tree first.
- **Tap to skip** — clicking or touching anywhere blanks the screen and shows the next tree as soon as it is ready (the auto-advance timer restarts). The mouse cursor is hidden.
- **`liteanim=1`** — optional: replays the tree growing dot by dot (about 8 s), then fades the glow in. Off by default.

`ssinterval`, `discoverbatch`, `glow`, `fruit`, `unlit` (whole-screen unlit LED lattice) and `canbg` work as usual. Tuning constants (`LITE_*`) are grouped together near the top of the script.

A complete offline Pi Zero 2 W build (panel setup, kiosk launch, read-only filesystem, troubleshooting) is documented in [`LEDBonsai-PiZero-SETUP.md`](LEDBonsai-PiZero-SETUP.md).

Kiosk example (Raspberry Pi):
```
chromium --kiosk "http://your-host/ledbonsai.html?lite=1"
```

---

## Version History

| Version | Changes |
|---|---|
| **1.55** | Discovery refitted to 310 new blind ratings: it now picks a tree type first (better-liked types a little more often), then the tree with the fullest, most solid foliage. Random trees no longer come out small or thin: at least 10 layers on Classic and the Fibonacci types, and at least 9 layers and branch length 19 on the others. Existing links and pins are unchanged; the Tree of the Day changes |
| **1.54** | Redrew Cloud Pads and Windswept: tapered trunks with roots, rounded clouds and wind-combed plumes with their own light and shadow, bleached deadwood and drifting leaves. Clustered and Lit shading now follow each cloud. Breaking for these two types only: their existing links and pins show a different tree. The Tree of the Day may also change |
| **1.53** | New favicon: a green cloud-pad bonsai in a blue pot, easier to recognize in a browser tab |
| **1.52** | Redrew Offset Fibonacci with a clear main line, side limbs on both sides and foliage that stays above the pot. Breaking for Offset Fibonacci only: existing Offset Fibonacci links and pins show a different tree. The Tree of the Day may also change |
| **1.51** | Gave the bowl pot a wide, flat base so it looks like it could stand |
| **1.50** | Discovery now avoids trees whose foliage hides the pot. The Tree of the Day may change |
| **1.49** | Added pot shapes (bowl, deep cascade, stone slab) and ground cover (moss, gravel), matched to the tree by default. Existing links and pins keep their plain tray; the Tree of the Day keeps its tree and gains a matched pot |
| **1.48** | Light and shadow on trunks and branches: lit from the upper left, darker on the far side and under foliage. Tree shapes, foliage and the Tree of the Day are unchanged; bark colors differ |
| **1.47** | Thicker, tapered trunks with flared roots on Classic and the three Fibonacci types. Existing links and pins keep every branch and leaf and gain wood around the trunk. The Tree of the Day may change |
| **1.46** | Cloud Pads now come upright, leaning or twin-trunked, and from sparse to full. Breaking for Cloud Pads only: existing Cloud Pads links and pins show a different tree. The Tree of the Day may also change |
| **1.45** | Redrew Windswept with branches of varied length and pitch, fine twigs and windward stubs. Breaking for Windswept only: existing Windswept links and pins show a different tree. The Tree of the Day may also change |
| **1.44** | Redrew Cascade so it always falls below the pot, with an S-curved trunk and stepped, trailing foliage. Breaking for Cascade only: existing Cascade links and pins show a different tree. The Tree of the Day may also change |
| **1.43** | Unattended displays: with discovery on, the pot color no longer sticks after the first tree, Winter Bare no longer appears twice as often as other palettes, and auto-advance recovers from errors; Randomize All varies pot size and avoids overgrown trees; kiosk examples use discovery. Existing links and pins are unchanged, but the Tree of the Day changes |
| **1.42** | Added Tree of the Day: a date-seeded tree that is the same for everyone (button, and `daily=1` for bookmarks) |
| **1.41** | The main display is now drawn on a canvas instead of thousands of text elements; no intended visual change. Groundwork for ambient motion |
| **1.40** | Added Cloud Pads and Windswept tree types; discovery now credits leaning trunks and compares each tree with its own type, so it shows a balanced mix |
| **1.39** | Added Leaf Shading (gradient, clustered, lit from above; `shade` parameter) and eight palettes: Aurora, Deep-Sea Coral, Flowering Plum, Ginkgo, Handheld Green, Sumi Ink, Synthwave, Ukiyo-e |
| **1.38** | Fixed the layer limit cutting animated Classic and Cascade trees to 9 layers, and share links from Instant mode opening as a different tree; dense trees now grow in the same time as medium ones; palettes and tree types each defined in one place |
| **1.37** | Lite mode: a tap now blanks the screen immediately and shows the next tree when ready |
| **1.36** | Lite mode: tap/click anywhere to advance to the next tree; hide the mouse cursor |
| **1.35** | Added Lite mode (`lite=1`, optional `liteanim=1`): canvas renderer with square LEDs, cheap bloom glow, best-of-N discovery and 300 s auto-advance for low-power displays (Pi Zero 2 W). Non-breaking — full app unchanged |
| **1.34** | Realism pass 2: recalibrated the quality metric on 600 ratings (trunk-led, size now a sweet-spot rather than "bigger=better"); trimmed the randomize size range to the sweet spot. Non-breaking |
| **1.33** | Realism pass 1: bias generation toward larger trees (randomize ranges + defaults raised); replaced the discovery quality score with a metric fitted to human ratings (size + readable trunk + foliage cohesion + openness). Non-breaking — existing seeds still reproduce |
| **1.32** | Updated "Inspired by" credit: replaced JSBonsai with a link to cbonsai (the actual upstream inspiration) |
| **1.31** | Disabled the Literati tree type (too sparse in the LED-dot medium; code retained, commented out); added an in-app **About & Help** modal; added a link to the GitHub repo |
| **1.30** | Animated rendering rewritten to update only changed LED cells in place (render hook) instead of re-serializing the whole grid every tick — large trees animate smoothly on low-power devices (Raspberry Pi) |
| **1.29** | Documentation: synced README and CLAUDE.md to current code — `ledbonsai.html` filename, full URL-parameter list, Seed Discovery section, focus-mode auto-hide and `hidectrl` kiosk note, and the `D` keyboard shortcut |
| **1.28** | Fixed malformed Wisteria palette swatch color; pin labels now name Literati and Cascade trees; removed dead JSBonsai credit link |
| **1.27** | Focus mode controls auto-hide after 3s inactivity; `hidectrl=1` URL param for permanent kiosk hide |
| **1.26** | Add `D` hotkey in focus mode to trigger seed discovery |
| **1.25** | Fix discover mode: layer count now clamped consistently with generate() so the rendered tree matches what was scored; raise scoring thresholds to prefer fuller trees (complexity upper bound 1200→2500, density sweet spot 0.15→0.22) |
| **1.24** | Added seed discovery mode: 🔭 button scans a batch of random trees and surfaces the highest-scoring one; integrates with screensaver via "Discover mode" checkbox; exposed via `discover` and `discoverbatch` URL params |
| **1.23** | Brightened branch and bark mark colors on Bioluminescent, Midnight, and Ember palettes for better visibility in bright environments |
| **1.22** | Added per-seed horizontal mirror flip so ~50% of seeds grow leftward, eliminating the consistent rightward bias; derived from seed hash so flip is deterministic without consuming RNG calls |
| **1.21** | Replaced favicon: glowing orb swapped for autumn-palette three-pad bonsai (red/orange/gold foliage, dark trunk, pot) |
| **1.20** | Changed default canvas background from Dark grey to Black |
| **1.19** | Fixed unlit panel dots (UNLIT_DOT was a space, UNLIT_COLOR was transparent — both now correctly set to `·` and `#2a2a2a`); unlit panel defaults to off; added Canvas Background selector (Dark grey, Black, White, Old parchment); background persists in share/pin URLs via `canbg` param |
| **1.18** | Added pause/resume functionality; comprehensive pin system improvements |
| **1.17** | Added fullscreen button to focus mode toolbar (Web Fullscreen API); auto-exits fullscreen when leaving focus mode; hidden on unsupported browsers; SVG icon toggles between enter/exit states |
| **1.16** | Replaced focus mode enter/exit button Unicode symbols (⛶/⊠) with inline SVG icons to fix colored rendering on Android Chrome |
| **1.15** | Replaced pause/play button Unicode symbols (⏸/▶) with inline SVG icons to fix colored rendering on Android Chrome; icon swap now handled by CSS class rather than JS textContent |
| **1.14** | Added `-webkit-appearance: none` and Unicode VS15 variation selectors to focus mode buttons to suppress Android Chrome emoji styling (partial fix, superseded by 1.15/1.16) |
| **1.13** | Fixed crash in `CascadeTree.drawLeavesAtTip` when using bare palettes (e.g. Winter Bare): added `palette.bare` early-exit guard, null-safety on `palette.leaves` and `palette.fruit.colors`, and a `null` color skip in the particle loop |
| **1.12** | Fixed focus mode fit-to-viewport: tree now uses `position: absolute` pinned to top-left with `translate + scale` transform, correctly centering at all sizes |
| **1.11** | Focus mode fit-to-viewport: switched to `transform-origin: top left` with explicit translate centering; use `window.innerHeight` instead of container height |
| **1.10** | Focus mode fit-to-viewport: use `window.innerWidth/Height` instead of `container.clientHeight` which was expanding to match tree size |
| **1.09** | Focus mode fit-to-viewport: subtract element padding from size measurement before computing scale |
| **1.08** | Monopodial tree type commented out pending further development; Literati renumbered to type 4, Cascade to type 5 |
| **1.07** | Monopodial: rewrote lateral placement as distributed whorls along trunk segments; lateral length anchored to `startLen` with floor |
| **1.06** | Cascade: direction-aware leaf clustering (`drawLeavesAtTip`) with 6 particles and gravity aligned to branch direction; Monopodial: increased `LATERAL_SCALE` and `MAX_LATERAL_DEPTH` |
| **1.05** | Cascade: draw vertical trunk segment between pot rim and cascade origin when `trunkRise > 0` |
| **1.04** | Cascade: randomized trunk emergence height (0–5 px above pot rim) per seed |
| **1.03** | Added Cascade (Kengai) tree type; `rootYOffset()` infrastructure on Tree base class for types that need vertical canvas space above the pot; refactored tree instantiation from switch statements to `TREE_CLASSES` array |
| **1.02** | Removed Weeping tree type |
| **1.01** | Added Monopodial, Weeping, and Literati tree types |
| **0.40** | Added Cyan and Hot Pink monochrome presets (8 total) |
| **0.39** | Added ⏭ skip/next button and **N** key shortcut in focus mode |
| **0.38** | Fixed palette name capitalization in selector display |
| **0.37** | Added 6 new palettes (Bioluminescent, Fog, Spring, Midnight, Dusk, Ember); alphabetized palette picker |
| **0.35** | Added pin system with persistent localStorage storage and slide-out drawer |
| **0.34** | Added pause/resume button for animation and screensaver countdown; Space key shortcut |
| **0.33** | Added version label to sidebar |
| **0.32** | Memory safety: automatic layer clamping to prevent OOM on 512 MB systems |

---

## License

MIT. See [`LICENSE`](LICENSE).
