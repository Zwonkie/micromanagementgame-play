# Tier 3 art: "Celestial ritual", the sky turns

Paths below are relative to this folder (`art/tier3/`); `manifest.json` lists every file with its size, tint and use. Sources: `art-src/tier3/` (`build.mjs` runs every set; `build-set<N>.mjs`, `preview-set<N>.mjs`). They reuse the Tier 1-2 helpers and never write to `art/tier1/` or `art/tier2/`. Same rules as Tiers 1-2: node layers and icons are white (tint in the engine), drawn at 2x, shown at scale 0.5 for 100% zoom, anchored at their centre.

```
node art-src/tier3/build.mjs --svg-only            # SVG + manifest, no dependencies
PLAYWRIGHT_CORE=.../playwright-core/index.mjs CHROMIUM=.../chrome node art-src/tier3/build.mjs   # + PNG exports
node art-src/tier3/preview-set5.mjs                 # contact sheet preview-set5.html
RESVG=.../@resvg/resvg-js/index.js node art-src/tier3/build.mjs   # PNG exports where Chromium cannot start (set 6 on)
node art-src/tier3/preview-set6.mjs                 # contact sheet preview-set6.html
```

# Set 5 (ZWO-92): the Eclipse slice (build step 1)

## Palette (`manifest.palette`, `ui/tier3-ui.css`)

- **Starlight** `#F4B8D8`, a pale dawn rose: away from Starsilver (lilac-white), gold, pilgrim red and Bond violet. Its shape mark is the **eight-point star** (every Tier 1-2 star has four points), so Starlight things read apart in greyscale too. Every Constellation takes this tint whatever its sector.
- **Eclipse dark** `#07060C`: the black disc with a thin bright rim, used by the Eclipse node, the Threshold keystone and the sweep.

## Node types (`manifest.nodeTypes`, `nodeNotes`)

| Type | Canvas / body (2x) | States | Look |
|---|---|---|---|
| `eclipse` | 176 / 120 | dim, canbuy (ready), disabled | A dark disc with a thin rim, an inner limb ring and four notches. `node_eclipse_corona.svg`: corona streamers; show it only in `canbuy`, between glow and state, and turn it slowly (about one turn per minute). `disabled` = dashed rim, no corona. The face never fills with light. |
| `constellation` | 120 / 72 | dim, locked, canbuy, owned, maxed | An eight-point star body with a small four-dot star figure over its top. Level pips `node_constellation_lvl{1..5}.svg`: five eight-point stars under the bottom point, filled vs open. `maxed` = the gold ring, following the star outline, with ivory studs as in Tiers 1-2. |
| `threshold` | 144 / 84 | dim, locked, canbuy, owned | The Gateway family grown up: a hexagon under a **double** arch with a small eclipse disc as keystone, and double plinth feet. One shape for all four sectors, tinted by sector. |

## Overlay `remembered` (`manifest.overlays.remembered`)

`nodes/node_remembered_{96,120,144,176}.svg`: a faint dotted ring just outside the body and four tiny eight-point stars, over the `dim` layer of a node that was owned last run. Alpha is at most 0.5 (baked in). Choose the file by the node type's canvas size. The 176 file covers the Tier 2 stone, which was not on the list. Take it off when the node is bought again, and play `relight_pop`.

## Icons (`manifest.icons`, 48 grid)

`icon_eclipse` (a dark disc over a sun, a lit sliver, 12 rays at the rim), `icon_long_night` (crescent over a long horizon, stars), `icon_threshold` (double arch, eight-point star in it), `icon_corona` (furnace mouth with its flame, a corona over it), `icon_ember_memory` (a hearth inside the **echo outline**: a dashed thought-ring with a short echo arc; later "memory" icons reuse it, `echoOutline` in `art-src/tier3/icons.mjs`), `icon_kept_hearths` (three hearths under a closed bracket). Keys are the design's working ids; the four Thresholds share one icon.

## Starlight small icons, item, line

- `icons/ui/icon_starlight_{16,24}.svg`: a solid eight-point star (16 px), with a soft halo ring at 24 px. Checked beside Starsilver (bar + four-point star) and Aether (drop) at 16 px, in tint and in greyscale.
- `items/item_starlight.svg/.png` (96, 48 on screen): a dawn-rose eight-point star over the Tier 1 ground shadow. It is coloured, so do not tint it.
- `lines/line_threshold.svg/.png` (64 x 16): like `line_gateway`, but with an eight-point star bead every 32 screen px. Tint it with the sector tint and grow it from the stone over about 0.8 s.

## Effects (`manifest.effects`)

- `fx_eclipse_sweep.png`: 14 frames of 512 x 512, 4 columns (2048 x 2048), 12 fps. In **screen space**: centre it on the Altar and scale it to `max(viewW, viewH) / 360`. A sun and corona, a dark disc slides over them from the left, totality with a diamond flash, then a wave of shadow with a dawn-rose edge runs outward. The tree dims in code. Reduce motion: `fx_eclipse_sweep_still.png` (totality).
- `fx_relight_pop.png`: 8 frames of 256 x 256, 14 fps, at world scale 0.5 on the node. A small ivory ring, an eight-point glint and five motes. It is quieter than `gateway_open` because build orders play it often. Cap it at about 6 at once.

## Checks done (set 5)

- **Contact sheet** `preview-set5.html`: every state in tint at 150% and again in greyscale, the Threshold in four sector tints, the levels 0-5, `remembered` with and without on ten Tier 1-3 node types, icons at 48 and 24 px (ivory, tint, locked grey) on the panel colour, Starlight next to Starsilver and Aether, and every effect frame.
- **Pixi 8 (the repo's own) on the Vite dev server:** all 43 set-5 files load through `Assets.load` (SVGs at resolution 2) at their listed sizes. A test scene on the star-dust background at 100% and 200% drew the ready Eclipse with its corona, a level-3 Constellation, an East Threshold, a remembered dim node, the Threshold line, the item and the small icons.

# Set 6 (ZWO-97): readability, Thresholds and the East (build steps 2-3)

Items 6.1-6.6. Item 6.7 (redraw `art/tier2/fx/fx_tier3_ring*` with the 54-node layout) waits for the designer's Tier 3 tree-map and comes with a later set.

## 6.1 Sector jump buttons (`manifest.helpbar.jump`, `ui/helpbar/`)

- Five 32 x 32 buttons on the help bar: hub, east, north, south, west. Frame: `ui_jump_frame.svg` (normal), `ui_jump_frame_hover.svg` (hover and keyboard focus), `ui_jump_frame_current.svg` (the sector the view is centred on). 9-slice: file 64, slice 16 file px, border 8 css px, centre filled.
- Marks, 20 px (file 40, viewBox 24, white): `ui_jump_hub.svg` (the Altar), `ui_jump_east.svg` (falling star), `ui_jump_north.svg` (ringed planet), `ui_jump_south.svg` (quill), `ui_jump_west.svg` (hand and paw). They are the Tier 2 stone marks redrawn for 20 px. Tint: hub pale gold, East ember, North blue, South teal, West violet (`manifest.helpbar.jump.tint`).
- The looks differ by shape too: hover has a thicker gold line and corner studs; current has a double border (an inner ivory line) and larger studs.
- `ui/helpbar/helpbar.css` has `.mmg-jump`, `.mmg-jump--<sector>`, `.mmg-jump--current` and `.mmg-jump__mark` (the mark uses `.mmg-ico` from `../tier1/ui/tier1-ui.css`).

## 6.2 Alert Pill (`manifest.helpbar.alertPill`, `ui/helpbar/`)

- `ui_alert_pill.svg` and `ui_alert_pill_urgent.svg`: 9-slice, file 96, slice 32 file px, border 16 css px, centre filled. At the 32 px height the ends are half circles. Urgent has a double border.
- `ui_alert_mark.svg` (a ring with a dot, no bell) and `ui_alert_mark_urgent.svg` (two ringing arcs added): 20 px, white. Ivory normally, gold when urgent.
- `ui_alert_count.svg` (ivory, dark text) and `ui_alert_count_urgent.svg` (red with an ivory ring, ivory text): 9-slice, file 48, slice 16, border 8 css px, at least 16 x 16; it grows wider for 2+ digits. The game writes the count.
- Between the mark and the count you can show up to three 20 px alert marks. Reuse the Tier 2 far badges (`../tier2/ui/badges/`).
- States: empty = hidden (no art); 1+ = pill + mark + count; urgent = the urgent files plus a slow pulse (`.mmg-alert-pill--urgent`, off with Reduce motion).

## 6.3 Oath icons (`manifest.oaths`, 48 grid)

There are eight icons, two per Tier 2 stone. Tint them with the stone's sector tint, or ivory in the picker.
- Starfall (East): `icon_oath_bright_run.svg` (a short bright streak ending in a star burst) and `icon_oath_long_burn.svg` (a long low flame in a trough).
- Orrery (North): `icon_oath_clockwork_dawn.svg` (a gear rising over a horizon) and `icon_oath_deep_ledger.svg` (a thick book with three extra tabs).
- Ink (South): `icon_oath_resonant_hands.svg` (two open hands with sound rings) and `icon_oath_pendulum.svg` (a swinging weight, its arc and a ghost bob).
- Bond (West): `icon_oath_steady_delver.svg` (a figure going down stairs with a lantern) and `icon_oath_daredevil.svg` (a figure leaping a gap).

## 6.4 Overlay `ritual2_awakened` (`manifest.overlays.ritual2Awakened`)

- `nodes/node_ritual2_awakened.svg`, canvas 176. Use it on a lit Tier 2 stone whose Threshold is bought: over the `lit` state, under the icon, with the sector tint at alpha 0.9.
- It works like Tier 1's awakened overlay, scaled 1.3x to the Tier 2 stone: a second glow inside the face, an arc over the glyph ring, and the Tier 3 eight-point star on the face (the Tier 1 Oath star has four points).

## 6.5 Effect `threshold_open` (`manifest.effects.threshold_open`)

- `fx/fx_threshold_open.png`: 256 x 256 frames, 5 columns (1280 x 1024), with two rows of 10 frames at 12 fps. Play both rows together at world scale 0.5, centred on the Threshold.
- `flare` stays upright: the double arch traces from its feet to the keystone, flares, the eclipse keystone flashes with an eight-point glint and the hexagon fills with light.
- `roll` is drawn moving up. Rotate it so up points away from the hub: a ring of light and a fainter twin roll outward along the sector.
- The art is white and ivory, so you can tint it with the sector tint. Start `lines.threshold` on frame 3 and fade in `ritual2Awakened` from frame 4.
- Reduce motion: show `flare` frame 4 only and skip `roll`.

## 6.6 East icons (`manifest.icons`, 48 grid, Starlight tint on Constellations)

- `icon_bright_ledger.svg`: an open ledger, with an eight-point star on its page.
- `icon_exponential_furnace.svg`: a furnace with three flames that rise in steps.
- `icon_crucible_memory.svg`: a crucible in the echo outline, the same memory-kit mark as Ember Memory.
- `icon_dawn_purse.svg`: a tied purse with a sunrise on it.
- `icon_royal_assay.svg`: a balance with a small crest, over a coin.

## Checks done (set 6)

- **Contact sheet** `preview-set6.html`: the help bar at 100% and 200%, built with the real `helpbar.css` (jump buttons in all three looks, a normal pill and an urgent pill with Tier 2 badges), a greyscale copy, all 13 icons at 48 and 24 px (ivory, tint, locked grey) on the panel colour, the Tier 2 stone lit with and without the overlay next to Tier 1's awakened stone, and every effect frame.
- **Render check:** headless Chromium could not start in this container (system libraries missing), so the same content was drawn as an SVG contact sheet. It was rendered with resvg (`preview-set6.mjs --png`) in colour and in greyscale, and the 9-slices were put together by hand at 100% and 200%.
- **Files:** all 30 set-6 files are in `manifest.json`, the SVGs parse, and the Vite dev server serves each file with HTTP 200. The Pixi in-browser load check was **not** run, because there is no browser.
