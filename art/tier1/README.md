# Tier 1 art: "Celestial ritual" (sets 1 and 2)

Art for the upgrade tree (ZWO-13): node shapes and states, one icon per node, background, connection lines, window style and fonts. Source of truth: art brief rev 4 and tree map v3 (ZWO-1). Original art only; no real-world religious symbols.

- **Preview:** open `preview.html` from a web server (`npm run dev`, then `/art/tier1/preview.html`). It shows a 100% style frame with an open window, the whole tree in four scenarios, every node state in every branch tint, all icons at 48/24/20 px, the line strips and a colour-vision switch.
- **Machine-readable map:** `manifest.json` (file per node id, sizes, tints, layers). Read it rather than hard-coding paths.
- **Sources:** `art-src/tier1/` (not shipped). `build.mjs` writes every SVG here (`node art-src/tier1/build.mjs`, no dependencies). `icons.mjs` holds the hand-drawn icon paths. `export-png.mjs` makes the few PNG/JPEG exports.

## Conventions

| Item | Rule |
|---|---|
| Scale | Everything is drawn at **2x**. Show it at scale 0.5 for 100% zoom. Load SVGs with `data: { resolution: 2 }` so they stay sharp at 200% zoom. |
| Anchor | Every node layer and icon is a square file centred on the node position (anchor 0.5, 0.5). |
| Names | `type_name_state.ext` as in the brief: `node_key_canbuy.svg`, `icon_forge.svg`, `line_owned.png`. Icon names are node ids. |
| Colour | **White** parts are tinted by the engine (`sprite.tint`, a multiply, so white becomes the tint colour exactly). Coloured parts (bodies, gold maxed ring) are not tinted. |

## Node layers (bottom to top)

| Layer | File | Tint | Notes |
|---|---|---|---|
| Body | `nodes/node_<type>_base.svg` | none | Engraved dark metal; stone for `ritual` and `altar`. Alpha 0.6 when dim. |
| Glow | `nodes/node_<type>_glow.svg` | branch | Blurred halo. Only visible while animated (see below). |
| State | `nodes/node_<type>_<state>.svg` | branch (dim: dusk lilac `#6B5E8A`) | Outline, family marks and the "filled" light for owned. |
| Extra | `_maxed` / `_pulse` / `_working` / `_rays` | see below | One at a time. |
| Icon | `icons/icon_<id>.svg` | owned: ivory `#FFF3C4`; can buy: branch; locked: `#8C82AC` | Size `iconSize / 2` px, moved down by `iconOffsetY / 2` (ritual and altar icons sit on the stone face). Hidden when dim. |

**Branch tints:** hub `#E8D9A8`, forge `#F0A040`, automation `#8FB8E8`, character `#D86A6A`.

### Types, sizes and states

| Type | Family | File / shape px (2x) | States |
|---|---|---|---|
| core | circle + outer dial ring | 192 / 128 | owned, pulse |
| bonus | circle + inner ring | 96 / 64 | dim, locked, canbuy, owned, maxed |
| random (Glimmer) | dashed circle + 4 sparkles | 96 / 64 | dim, locked, canbuy, owned, maxed |
| display | double-framed tablet | 120 / 80 | dim, owned |
| utility | tablet + gear mark | 120 / 80 | dim, owned |
| key | double hexagon + 6 studs | 144 / 96 | dim, locked, canbuy, owned |
| unlock | single small hexagon | 96 / 64 | dim, locked, canbuy, owned |
| station | double diamond + 4 prongs | 120 / 80 | dim, locked, canbuy, owned, maxed (Bellows), working |
| ability | diamond + 4 diagonal rays | 96 / 64 | dim, locked, canbuy, owned, ready, cooldown |
| ritual | standing stone on a ground line | 144 / 96 tall | dim, locked, canbuy, lit |
| altar | wide stone slab | 144 / 104 wide | ready, rays |

`locked` = visible but not affordable (the game's "full" visibility). The brief's "hidden" Altar is simply not drawn.

### Animation recipes (engine side; switched off by "Reduce motion")

| Case | Recipe |
|---|---|
| Can buy | Glow alpha `0.35 + 0.35 * sin(t * 4)` (the current pulse). Reduce motion: steady 0.6. |
| Core "click me" (new save) | Glow plus `node_core_pulse.svg` (ivory), alpha pulsing as above, scale 1.0 to 1.06. |
| Maxed | `_maxed` on top of `_owned`, no tint (halo gold baked in). |
| Station working | `_owned` + `node_station_working.svg` (tint branch) rotating slowly (about 0.6 rad/s) + glow pulse. |
| Ability ready / cooldown | Blessed Fire: `_ready` when usable, `_cooldown` while cooling; draw the cooldown sweep as an arc on top. |
| Ritual lit | `_lit` + glow, slow pulse `sin(t * 1.5)`. |
| Altar appearing | Over about 1.2 s: body and `_ready` fade in and scale 0.85 to 1, glow ramps 0 to 1, `_rays` (ivory) fades in last. Then slow pulse on glow and rays. |

## Icons

`manifest.icons` maps every node id to its icon (60 nodes, 52 files). Notes:
- All 10 Glimmers use `icon_glimmer_veiled.svg` before level 1 (ZWO-7 F3). After that, use `manifest.statIcons[roll.stat]`, which reuses the matching node icon (for example `char.hpPct` → Vitality heart). `icon_glimmer.svg` is the generic fallback.
- Second Hearth and Third Hearth have their own icons (two and three furnace mouths), so the two unlocks differ.
- The Altar icon is an eye in a ring of light. It replaces the ⛩ placeholder (ZWO-7 F1).
- No system-font glyphs remain, so there are no empty boxes in any browser.

## Background

- **Star dust:** `bg/bg_stardust_tile.jpg`, a 2048 px seamless tile (JPEG: 68 KB vs 1.6 MB as PNG; it has no transparency). Draw it in **screen space** as a `TilingSprite` at tile scale 0.5, with slow parallax (`tilePosition = world position * 0.25`). Clear colour `#0D0B16`.
- **Geometry:** `bg/bg_geometry.svg`, in world space. The file's centre is The Vow and 1 file px = 1 world px (1 cell = 96). It uses plain strokes only, so load it as a vector: `Assets.load({ src, data: { parseAsGraphicsContext: true } })` → `new Graphics(ctx)`, centred on (0, 0). It stays sharp at every zoom. `bg_geometry.png` (2048, scale × 1.18) is a raster fallback.
- The brief asks for "hexagrams made of lines". A hexagram is the Star of David, which the same brief forbids, so the geometry uses circles, dial ticks, arcs, a hexagon and a 12-sided polygon instead. Small dots, not rings, mark the middle circle, because rings at node size read as dim nodes.

## Connection lines

64 x 16 strips (32 x 8 on screen), tileable along x. Use a `TilingSprite` of width `2 * length`, height 16, scale 0.5, anchor (0, 0.5), rotated from one node to the other.

| Kind | When | File | Tint, alpha |
|---|---|---|---|
| locked | otherwise | `line_locked.png` | `#6B5E8A`, 0.55 |
| open | one end owned and the other fully visible | `line_open.png` | ivory, 0.5 |
| owned | both ends owned | `line_owned.png` | branch, 0.85 |
| flow | over owned lines | `line_flow.png` (128 x 16) | ivory, 0.8; `tilePosition.x += 80 px/s` (40 px/s on screen) |

## Windows and fonts

`ui/tier1-ui.css` is a CSS-ready spec (tokens plus `.mmg-panel`, `.mmg-title`, `.mmg-kind`, `.mmg-divider`, `.mmg-button`, `.mmg-tab`, `.mmg-bar`). The game does not import it; merge what fits into `src/ui/styles.css`.
- Panel: `#1C1830` at 85% with a 6 px backdrop blur, a 1 px halo-gold line at 45%, and four corner ornaments (`ui_panel_corner_*.svg`, 24 px) drawn as stacked backgrounds on `::before`. `ui_panel_9slice.svg/.png` is the same frame as one 9-slice image (slice 40, border 20 px).
- Divider: `ui_divider.svg` under window titles.
- Bars: the sweet spot has end ticks and overheat is hatched, so neither relies on colour.
- **Fonts (SIL OFL 1.1, bundled in `fonts/`, licences included):** **Cinzel** (variable 400-700) for window titles, node labels and headings; **Inter** (variable 400-600) for numbers and body text, with `font-variant-numeric: tabular-nums` so counters do not jitter. Pixi `Text` needs the font loaded first: `await document.fonts.load('600 16px Cinzel')`. Recommended node labels: Cinzel 600, 11 px, with a dark 3 px outline. Hide labels below about 50% zoom, where they cannot be read anyway.

## Checks done

- **In the real game:** a local, uncommitted trial build (renderer swapped to these files) at 40%, 100% and 200% zoom. SVG textures loaded at resolution 2 are sharp at 200%; the geometry SVG parses as a Pixi `GraphicsContext`; line strips tile and scroll.
- **Colour vision:** Chromium's vision-deficiency emulation (protanopia, deuteranopia, tritanopia, achromatopsia). Every family reads by silhouette, and the states read by outline weight, fill, glow and the studded maxed ring. In full greyscale every node type and state is still distinct. Branch tints merge for some deficiencies; branches are also separated by position.

---

# Set 2 (ZWO-19): the Pilgrim, equipment, enemies, arena, dummy, Heat bar, order card

Brief rev 5, sections 6 to 9. Same look as set 1. **Preview:** the "Set 2" sections at the bottom of `preview.html` play every sheet from the manifest (arena scene with the real waves, the Pilgrim with a weapon switch, all enemy animations, items, dummy, live Heat bar and order card).

- **Sources:** `art-src/tier1/set2/*.mjs` (poses and shapes as numbers, plain SVG out). Build: `node art-src/tier1/build-set2.mjs` (needs headless Chromium for the PNG/JPEG exports, see the file header; `--svg-only` without a browser). It merges its entries into `manifest.json`; `build.mjs` (set 1) keeps them.
- **Scale:** like set 1, everything is drawn at **2x**. Draw sheets at scale 0.5 for the brief size.

## Sprite sheets (`manifest.sprites`)

PNG, transparent, frames left to right. Each entry has `frame` (px), `anchor` (feet / floor contact as a fraction of the frame), `facing`, and `anims: { name: { row, frames, fps, loop } }`. Animations with `cols` / `rows` wrap (boss only). One-shot animations (`loop: false`) hold their last frame. Frame of animation `a` at index `f`: `x = (f % cols) * fw`, `y = (a.row + floor(f / cols)) * fh`, with `cols = a.cols ?? a.frames`.

| Sprite | Frame (file) | On screen | Animations (frames) | File |
|---|---|---|---|---|
| The Pilgrim | 256 x 256 | 128 | idle 6 (loop), attack 6, cleave 6, hit 2, defeat 4, victory 4 | `char/char_pilgrim_body.png` + one weapon overlay |
| Imp | 192 x 192 | 96 | idle 4, attack 4, death 4 | `enemies/enemy_imp.png` |
| Cinder Hound | 256 x 192 | 128 x 96 | idle 4, attack 4, death 4 | `enemies/enemy_cinder_hound.png` |
| Halo Sentinel | 256 x 320 | 128 x 160 | idle 4, attack 4, death 4 | `enemies/enemy_halo_sentinel.png` |
| Wrath Fiend | 256 x 256 | 128 | idle 4, attack 4, death 4 | `enemies/enemy_wrath_fiend.png` |
| Seraph Herald (boss) | 512 x 512 | 256 | idle 6, attack 6, judgement 8, death 8 | `enemies/enemy_seraph_herald_<anim>.png` (4 columns each, under the 2048 px limit) |
| Training dummy | 192 x 256 | 96 x 128 | idle 1, hit 2 | `arena/arena_dummy.png` |

**The Pilgrim's weapon.** The body sheet has no weapon. Draw the body, then **one** overlay sheet with the same frame: `char_pilgrim_weapon_staff.png` when no weapon is equipped, else `_copper`, `_iron` or `_steel` (by the weapon id prefix). The overlay holds the weapon, the hand on its grip and the swing trail, so the gear the player forged is visible in every fight. Armour and charm do not change the sprite in Tier 1 (brief §7).

**Faces and flipping.** The Pilgrim faces right and all enemies face left, as in the brief; no flipping is needed. The Pilgrim's figure is about 72 px tall on screen inside his 128 px frame (the rest is room for the weapon arc).

**Speeds** are the `fps` values in the manifest (8 to 12). Suggested use: idle loops; attack / cleave / hit play once per event and return to idle; death and defeat hold the last frame; victory holds its last frame (the weapon glints).

**Deaths without gore.** Demons burn out: cracks blaze, the body crumbles to ash and embers. Angels break apart: rings scatter, the shield splits, light motes rise. The Herald's **Judgement** draws a pillar of light at the left edge of its own frame, on the Pilgrim's side; the game may also flash the Pilgrim when it lands.

## Equipment and portrait

- `items/item_<item id>.svg` (+ `.png` at 192): the 9 items, coloured (not tinted), transparent, for a dark panel. Copper = warm, mid value, plain hammered shapes, cord; iron = dark, heavy, rivets and bands; steel = bright with a sheen, fine engraving, the most parts. They separate in greyscale by value and silhouette, not only by hue. `manifest.items` maps every item id.
- `items/item_ingot_<metal>.svg`: coloured ingots for the order card (and any inventory). The tintable 16/24 px ingot icons of brief §5 are a separate list.
- `char/char_pilgrim_portrait.svg` (+ `.png` at 512): head and shoulders, opaque, with its own dark background, dial halo and gold frame line. It replaces the placeholder `Portrait` in the character window and the fight view.

## Arena (`manifest.arena`)

`arena/arena_bg.jpg`, 1920 x 720 (960 x 360 on screen), opaque. A ritual disc of light floating in the night sky, two dim ritual stones at its rim. Put sprite anchors on `groundY` (572 file px = 286 on screen). Suggested x: Pilgrim 560, foes 1180 / 1380 / 1560, boss 1400 (file px). When the window is narrower, scale the background to cover and keep the floor line.

## Forge UI (`manifest.forgeUi`)

**Heat bar** (240 x 24): three SVG layers, drawn at 2x:

| Layer | File | Notes |
|---|---|---|
| Track | `ui/ui_heat_track.svg` | Dark well with faint zone tints |
| Fill | `ui/ui_heat_fill.svg` | Cool red to ember to hot ivory; crop it to the value (the well is 2.083% to 97.917% of the width) |
| Overlay | `ui/ui_heat_overlay.svg` | Frame, 10% ticks, **sweet-spot brackets** at 70% and 90% with notches pointing in, **hatched overheat** from 90% |
| Needle | `ui/ui_heat_needle.svg` | Optional value marker (8 x 24 on screen), centred on the value |

The zones read without colour: brackets and a dotted top line mark the sweet spot, diagonal hatching marks overheat. CSS: `.mmg-heat` with `--heat: 0..1` in `ui/tier1-ui.css`. The marks are baked at 70 / 90 / 100%. If the config bands change, use `.mmg-heat--css` with `--sweet-from` / `--sweet-to` (same marks drawn by CSS).

**Merchant order card** (280 x 72): `ui/ui_order_card.svg` is the frame with an ingot well (left), a text area, a countdown-ring track and room for the Fill button, plus a wax-sealed scroll mark in the corner. Slot positions are in `manifest.forgeUi.orderCard.slots` and in `.mmg-order` (`tier1-ui.css`). Countdown arc: an inline `<svg class="ring" viewBox="0 0 30 30"><circle cx="15" cy="15" r="15" pathLength="100"/></svg>` with `--left: 0..1` on `.mmg-order`. The arc shortens, so time left reads without colour. Node badge while an order is open: `ui/ui_order_badge.svg`, 20 x 20 on screen, at the Trade Post node's top-right.

## Style decisions in set 2 (to confirm with the Game Systems Designer)

1. **No cross shapes.** The training dummy has no crossbar: its straw arms hang in an A-shape and the stake stands in a braced block. Weapon guards and the iron ward avoid a cross reading.
2. **No real-world religious objects.** The Steel Halo is a dial ring with a floating orb (eight spokes read as a dharma wheel). The Seraph Herald has no light stem under it (a radiant disc on a stem reads as a monstrance); a pool of light and drifting motes sit beneath it instead.
3. **The Pilgrim** wears a travel hood, a short beard and a scarf in the character tint (`#D86A6A`, muted). His walking staff is the "no weapon" look; the three forged weapons replace it via the overlay sheets.
4. **Swing trails** for attack and cleave are part of the weapon overlays (they follow each weapon's length and metal). Hit sparks and other effects come in set 3.

## Checks done (set 2)

- Every sheet and image was rendered from its source and checked frame by frame, and in the preview at game scale on the arena background.
- Greyscale: the three metals separate by value and shape; the Heat bar zones read by brackets and hatching.
- The game still type-checks and its 114 tests pass with the extended manifest (no game code changed).
- Sizes: the Herald's four sheets are 0.7 to 1.5 MB each (about 4.8 MB). Load them when the Altar window opens, not at start-up.
