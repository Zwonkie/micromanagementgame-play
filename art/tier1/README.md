# Tier 1 tree art: "Celestial ritual" (set 1)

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
