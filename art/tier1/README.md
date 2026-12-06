# Tier 1 art: "Celestial ritual" (sets 1 to 4)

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

---

# Set 3 (ZWO-28): combat and Forge effects, and the Tier complete moment

Brief rev 6, section 9 (rows "Effects" and "Tier complete") and section 10. Same look as sets 1 and 2. **Preview:** the "Set 3" sections at the bottom of `preview.html`: an arena loop with every combat effect, every effect row looping on its own (tree effects shown with their node), the Tier complete sequence on the whole tree (it plays after the pop-up is closed; the pop-up mock-up with the crest sits beside it), and a **Reduce motion** switch that shows each fallback. `?s3t=2.3` freezes the set-3 demos at that time.

- **Sources:** `art-src/tier1/set3/effects.mjs` (combat and Forge effects) and `set3/tier.mjs` (Tier complete), plain SVG from numbers. Build: `node art-src/tier1/build-set3.mjs` (headless Chromium for the PNGs, as for set 2; `--svg-only` without a browser). It merges `effects` into `manifest.json`; `build.mjs` and `build-set2.mjs` keep it.
- `art-src/tier1/shapes.mjs` now holds the set-1 node silhouettes and family marks, shared by `build.mjs` and the Tier complete ring (moved, not changed: set 1 rebuilds byte for byte).

## Effect sheets (`manifest.effects`)

PNG with transparency, 256 x 256 frames (128 x 128 on screen at scale 0.5), one row per animation. Same layout as `manifest.sprites`, so the game's `frameRect` / `frameAt` work on them unchanged: frame f of anim a is at `x = (f % cols) * 256`, `y = (a.row + floor(f / cols)) * 256`, `cols = a.cols ?? a.frames`. `anchor` is the point you put on the target (fraction of the frame). One-shots end on an empty or nearly empty frame: remove them after the last frame. Normal alpha blending; no additive blend needed. In the Altar fight use the arena layout scale (like the sprites); on the tree use world scale 0.5 (like the node layers).

| Effect | File | Rows (frames, fps) | Anchor | Where | Reduce motion |
|---|---|---|---|---|---|
| Hit spark | `fx/fx_hit_spark.png` | `strike` 8 @ 20, `ability` 8 @ 20, `hurt` 8 @ 20 | centre | Fight: `strike` on a foe hit by the Pilgrim, `ability` on a foe hit by Cleave, `hurt` on the Pilgrim (enemyHit / enemyAbility). Centre on the body: halfway between the feet and `headY()` | frame 1 for 0.12 s, fade 0.1 s (or skip: the number shows the hit) |
| Heal glow | `fx/fx_heal_glow.png` | `heal` 10 @ 12 (5 cols) | feet (0.5, 0.852) | Fight: on the Pilgrim's anchor for heal / waveHeal | frame 4 for 0.3 s, fade 0.3 s |
| The Altar appearing | `fx/fx_altar_appear.png` | `appear` 12 @ 10 (6 cols) | centre | Tree: over the Altar node, with the set-1 recipe (node fades in and scales 0.85 to 1 over 1.2 s). The flash (frame 5) is where the node reaches full alpha | node fades in 0.3 s; frame 7 fades out 0.4 s |
| Blessed Fire aura | `fx/fx_blessed_fire_aura.png` | `aura` 8 @ 10, **loop** | centre | Tree: **under** the Forge node while Blessed Fire is active; fade in / out 0.3 s | frame 0, static while active |
| Ingot pop | `fx/fx_ingot_pop.png` | `copper`, `iron`, `steel`, 8 @ 12 each | (0.5, 0.66) = where the ingot rests | Forge window by the stock readout (scale 0.5), or over the smelter / crucible / anvil node (world scale 0.35). Row = metal of what finished (equipment: its `metal`). At most one per node per 0.5 s | frame 3 for 0.3 s, fade 0.3 s |
| Overheat puff | `fx/fx_overheat_puff.png` | `puff` 8 @ 12 | (0.5, 0.703) = furnace mouth | On the smelter node centre when Heat enters overheat; replay every 1.5 s while overheated. Optional at the Heat bar's right end (scale 0.35) | frame 2 for 0.4 s, fade 0.4 s, once |
| Merchant order filled | `fx/fx_order_filled.png` | `filled` 12 @ 12 (6 cols) | centre | Over the order card when Fill succeeds (scale 0.5), optionally on the Trade Post node. **No sound in Tier 1**: the bell's ring is drawn as arcs | frame 3 for 0.4 s, fade 0.4 s |

Hits are 20 fps (0.4 s) on purpose: a hit must be quick, and the fight runs at up to 4x. Everything else is 10 to 12 fps, as in the brief. Total size of the seven sheets: about 1.8 MB; load them with the Altar / Forge windows, not at start-up.

**"You bought it" (ZWO-25).** The code-drawn ring and "Lv N" label stay as they are. I did not make a sprite for it: the code version already reads well and follows the branch tint, so a sheet would add bytes without a clear gain.

## Tier complete (`manifest.effects.tier_complete`)

A ring of 24 new, dim nodes grows around the tree after the First Trial is won: all five shape families, four big hexagons (new keys) at north / east / south / west, each joined by a root line to a Tier 1 ritual stone, so the ring visibly grows out of the old tree. Ring radius 14 cells (1344 world px) around The Vow.

**When:** after the victory, not during the fight. The "Tier 1 complete" pop-up opens 0.8 s after the last blow (ZWO-29 X1). When the player closes it (Continue), close the Altar window, ease the camera out to fit the tree and the ring, and play the sequence (about 3.2 s). So the pop-up announces the win, and the tree then shows what it means. A won save loaded later shows only the static overlay.

| Part | File | Notes |
|---|---|---|
| Static overlay (lines + nodes) | `fx/fx_tier_ring.svg` | World space like `bg/bg_geometry.svg`: centre = The Vow, 1 file px = 1 world px, 3072 x 3072. Plain fills and strokes, no transforms, so it loads as a vector: `Assets.load({ src, data: { parseAsGraphicsContext: true } })` → `new Graphics(ctx)` at (0, 0). Checked in Pixi 8: parses (130 instructions) and draws at 30% and 100% zoom. Pixi ignores `stroke-dasharray`, so the root lines draw solid there (fine). Layer: over the background geometry, under the Tier 1 lines and nodes |
| Split layers | `fx/fx_tier_ring_lines.svg`, `fx/fx_tier_ring_nodes.svg` | The same overlay in two parts, for the animation |
| Raster fallback | `fx/fx_tier_ring.png` | 2048 x 2048 (the brief's 1024 x 1024 at 2x), 1 px = 1.5 world px |
| Node sprout | `fx/fx_tier_sprout.png` | One row per node type (`key`, `bonus`, `random`, `unlock`, `station`, `ability`, `display`, `ritual`), 8 frames @ 12, centred. A seed of light bursts, the outline traces itself in ivory and cools to lilac, the body fills in. The **last frame is exactly the overlay's dim node**, so the swap is invisible. Draw at world scale 0.5 |
| Pop-up crest (optional) | `ui/ui_tier_complete_crest.svg` | 240 x 80 header for the pop-up, above the title: an arc of the new ring with the middle key lit in gold |

`ring.nodes` lists the 24 nodes (`type`, world `x` / `y`, `angle`, `delay`); `ring.roots` lists the four root lines. Timeline (`timeline` in the manifest):

| At (s) | For (s) | What |
|---|---|---|
| 0 | 0.6 | Camera eases out to fit the tree and the ring (zoom about 0.3, centre on The Vow) |
| 0.4 | 1.0 | Wave: a circle from The Vow to the ring radius, Graphics stroke ivory `#FFF3C4`, width 3 / zoom, alpha 0.9 → 0, radius eased out. The four ritual stones flash their glow as it passes |
| 1.2 | 1.6 | `lines` layer alpha 0 → 1 (or a growing circular mask) |
| 1.4 | 1.4 | Each ring node plays its `sprout` row at 1.4 s + its `delay` (0.15 to 0.81 s): the ring grows from the four keys both ways round and closes in the middle of each quarter |
| 3.2 | 0.3 | Swap the sprouts for the static `nodes` layer; the player takes over |

**Reduce motion:** no camera move, wave or sprouts. When the pop-up closes, fade in `fx_tier_ring.svg` over 0.6 s.

## Style decisions in set 3 (to confirm with the Game Systems Designer)

1. **Heal uses the game's heal green** (`#9FD89A`, the colour of the "+N" heal numbers) with ivory motes, the one colour outside the brief palette, so the glow and the number read as one event. It is a floor ring, a soft column and rising motes; nothing is centred behind the Pilgrim's head (no halo).
2. **Damage to the Pilgrim is red** (`hurt` spark: blood red and ember) whoever hits him, angel or demon; hits he deals are ivory and gold. The colour says who took the damage, not which faction dealt it.
3. **The Blessed Fire aura** is gold-and-ember flame tongues around the Forge node, a turning dial ring and a small floating halo over the node (the halo from the Blessed Fire icon; it sits over a node, not over a person).
4. **The bell is a hand bell** (the Merchant's Bell icon, coloured gold), and its ring is drawn as arcs of light, because there is no sound in Tier 1.
5. **Tier complete ring:** 24 dim nodes at 14 cells, all five families, four keys at the compass points linked to the four ritual stones. They use the set-1 "dim" look (dusk lilac outline at 50%, body at 60%), so they read as "not yet reachable". Tier 2's real layout is not designed yet: the ring is a promise, and its nodes are not clickable.
6. **No cross shapes, no eight-spoked wheels, no hexagrams:** the hit flash is a lozenge with an off-axis splinter, sparks fly in an uneven fan, dial rings use 12 or 24 ticks.

## Checks done (set 3)

- Every sheet rendered from source and checked frame by frame on the night background, and in the preview at game scale on the arena and on the tree.
- Reduce motion: every effect has a fallback in the manifest, and the preview's switch plays each one.
- The Tier complete overlay loads in Pixi 8 as a `GraphicsContext` (see above).
- Set 1 rebuilds byte for byte after the `shapes.mjs` move. The game still type-checks and its 166 tests pass with the extended manifest (no game code changed).

---

# Set 4 (ZWO-35): the 20 small icons

Brief §5, "Also needed as small icons". Same line style as the node icons. **Preview:** the "Set 4" section at the bottom of `preview.html`: every icon at 16 and 24 px on the panel and night colours in three tints, a **Zoom** switch (100 / 150 / 200%, or `?s4zoom=2`), and mock-ups of the Coin Purse, Stockpile, Pilgrim stats and order card using them.

- **Sources:** `art-src/tier1/set4/small-icons.mjs` (paths on a 24-unit grid). Build: `node art-src/tier1/build-set4.mjs` (no dependencies, no browser). It merges `smallIcons` into `manifest.json`; `build.mjs` keeps it.
- **Files:** `icons/ui/icon_<id>_16.svg` and `icon_<id>_24.svg`. The number is the **on-screen** size. Files are drawn at 2x (32 and 48 px, viewBox 24). The 16 px file has a thicker line and drops the finest marks, so use the file made for the size you show; do not scale the 24 px file down.
- **Colour:** white on transparent. In the DOM use the `.mmg-ico` mask helper in `ui/tier1-ui.css` (colour = `currentColor`; `.mmg-ico--24` for 24 px; `.mmg-ico--coin`, `--insight`, `--copper`, `--iron`, `--steel`, `--heat`, `--power`, `--hp` set the suggested tints). Put an **absolute** URL in `--ico` (`url(/art/tier1/icons/ui/icon_coin_16.svg)`, or `ART_BASE + path`): a relative `url()` inside a CSS variable resolves against the stylesheet, not the page. In Pixi use `sprite.tint`. `manifest.smallIcons.<id>.tint` is a suggestion; `"text"` means the colour of the text beside it.

| id | Icon | Marks | Where |
|---|---|---|---|
| `coin` | Coin with a lozenge stamp | | Coin Purse, prices, sell buttons |
| `insight` | Eye with a star pupil | | Insight Lens, Insight prices |
| `ore_copper` | Rounded nugget | plain, one facet line | stock readouts, rule pickers |
| `ore_iron` | Angular chunk | rivet dots | stock readouts, rule pickers |
| `ingot_copper` | Bar | plain | stock, smelter rows, order card |
| `ingot_iron` | Bar | two rivet dots | stock, smelter / crucible rows |
| `ingot_steel` | Bar | bevel line and a glint | stock, crucible row |
| `heat` | Flame | inner flame at 24 px | Heat bar label / value |
| `power` | Lightning bolt | | Character and Altar Power |
| `hp` | Heart | | Max HP, fight HUD |
| `attack` | Guardless blade, round pommel | | Attack |
| `defence` | Shield with a boss | | Defence |
| `attack_speed` | Double chevron with speed lines | | Attacks per second |
| `pin` / `unpin` | Push pin (solid head); unpin is struck through | | window header, pinned panel |
| `lock` | Padlock | keyhole | locked rows and buttons |
| `close` | X | | window header, modals |
| `settings` | Six-tooth gear | | Settings button |
| `order` | Open scroll between two rolls, wax seal | | order card, order notices |
| `collapse` | Chevron into a bar | | window header "Collapse" |

Material keys match `data/tier1/items.json`. Ores are rough chunks and ingots are bars, and copper / iron / steel are plain / dotted / bevelled-with-a-glint, so the five read apart side by side without colour.

## Style decisions in set 4 (to confirm with the Game Systems Designer)

1. **Attack has no crossguard.** A sword with a guard is an upright with a crossbar (a cross shape), so the blade is guardless with a round pommel.
2. **Settings is a six-tooth gear**, not eight (eight spokes or teeth read as a dharma wheel).
3. **Power is a lightning bolt.** It is the game's combined strength number and needs a shape that is not a stat (heart, blade, shield).
4. **Merchant order** repeats the scroll and wax seal of the order card's corner mark (set 2), in line form.

## Checks done (set 4)

- Every icon at 16 and 24 px, at 1x and 2x device pixels and at 100 / 150 / 200% zoom, on the panel (`#1C1830`) and night (`#0D0B16`) colours, in the suggested tint, ivory and muted lilac (headless Chromium, mask-tinted as in the game).
- The five metal icons read apart side by side in a stock row, also in the muted single colour.
- The game still type-checks and its tests pass with the extended manifest (no game code changed).
