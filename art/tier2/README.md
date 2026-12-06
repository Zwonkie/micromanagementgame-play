# Tier 2 art: "Celestial ritual" (set 1)

Set 1 (ZWO-53) is the art the first hour of Tier 2 shows. The source is `tier2-art-needs` on ZWO-15: §2 palette, §3 node shapes and states, and §4 icons 1-8, 15-18, 33-35 and 45-47. It follows the Tier 1 art brief (ZWO-1), and every Tier 1 rule still applies: see `../tier1/README.md`. Original art only. No real-world religious symbols.

- **Folder:** `public/art/tier2/` has the same subfolders as Tier 1 (`nodes/`, `icons/`, `icons/ui/`, `lines/`, `items/`, `ui/`). Paths in `manifest.json` are relative to `art/tier2/`. Fonts, the background, the Tier 1 node types and the layer rules stay in `../tier1/manifest.json`. Load both manifests. Nothing in `art/tier1/` was changed.
- **Preview:** `preview.html` is the contact sheet (`npm run dev`, then `/art/tier2/preview.html`). It works from the file system too. It tints layers with a multiply filter, the same way `sprite.tint` does.
- **Sources:** `art-src/tier2/` (not shipped). `node art-src/tier2/build.mjs` writes every SVG and the manifest (no dependencies). Add `--png` for the two PNG exports (headless Chromium through `PLAYWRIGHT_CORE`, and optionally `CHROMIUM` for the executable). `node art-src/tier2/preview.mjs` rewrites the preview. The build reads the Tier 1 shape and icon helpers but never writes to `art/tier1/`.

## Palette additions (`manifest.palette`, `ui/tier2-ui.css`)

| Use | Colour | Hex | How it reads apart from Tier 1 |
|---|---|---|---|
| Scriptorium branch, Aether | Aether teal | `#6FE3D2` | Automation blue `#8FB8E8` is a gear and tablet world. The Scriptorium nodes carry books, lecterns, quills and drops. |
| Summoning Circle branch, Familiars | Bond violet | `#B48CF0` | Familiar nodes have their own silhouette: a diamond with a creature head. |
| Starsilver, Astral Ore | Starsilver white-lilac | `#DCD8FF` | Steel is blue-white, with a white sheen band and a glint. Starsilver is lilac-white, with a faceted top, a faint starfield and a star cut into the face. The small icons differ by marks too (see below). |

Sector tints (`manifest.branchTint`): Forge II ember, Automation II clockwork blue, Pilgrim II pilgrim red, Scriptorium teal, Circle violet, Plenty II pale gold.

## New node types (`manifest.nodeTypes`)

These use the same layers and recipes as Tier 1: base (no tint, alpha 0.6 when dim), then glow (branch tint, animated alpha), then state (branch tint; dusk lilac when dim), then extras, then the icon (`iconSize / 2` px, moved down by `iconOffsetY / 2`).

| Type | Family | File / body px (2x) | States | Marks |
|---|---|---|---|---|
| `gateway` | small hexagon (unlock) | 120 / 72 | dim, locked, canbuy, owned | Arch over the top with a keystone, and plinth feet under the two vertical sides. Larger than a Tier 1 unlock (72 vs 64). One icon for all four Gateways, tinted by sector. |
| `familiar` | diamond (operate) | 120 / 72 | dim, locked, canbuy, owned, maxed, sleeping | A creature head with pointed ears sits on the top point. **Sleeping** (upkeep unpaid): the outline is dashed and faded and the eyes are closed. Draw the base at alpha 0.75 and the icon in locked grey `#8C82AC`. **Maxed** (Bond 5): the gold ring on top of owned, not tinted. It breaks around the head. |
| `ritual2` | tall standing stone | 176 / 124 tall | dim, locked, canbuy, lit | 1.3x the Tier 1 stone in height and width. A ring of twelve carved glyphs surrounds the icon, and it stands on a stepped plinth. When lit, it floats **two** rings (Tier 1 floats one). Use the Tier 1 recipes (lit: slow pulse). |

## Overlays on Tier 1 types (`manifest.overlays`)

| Overlay | File | On | Notes |
|---|---|---|---|
| Ability ranks | `nodes/node_ability_rank{1,2,3}.svg` | Tier 1 `ability` (canvas 96), over the state layer, branch tint | Three lozenge pips under the bottom point. Filled = rank written. Open = rank still to write. Do not draw it before rank 1. |
| Awakened stone | `nodes/node_ritual_awakened.svg` | Tier 1 `ritual` (canvas 144), over `_lit`, under the icon, branch tint | An Oath is sworn: a second glow inside the stone and a star on its face. Pulse it half a cycle out of phase with the lit glow. |
| Aligned | `nodes/node_key_aligned.svg` | Tier 1 `key` (the Scriptorium), Aether teal | A ring track (r 64, 6 ticks) and a dark badge at the top right (file px 42, -44, r 15). **The game draws** the countdown arc over the track: ivory, width 4, starting at the top and running clockwise, shrinking over 30 s. It also draws the aligned metal's 24 px small icon (22 file px) centred on the badge: `ingot_copper`, `ingot_iron` or `ingot_steel` from Tier 1, or `ingot_starsilver` from here. |

## Icons (`manifest.icons`, `materialIcons`, `oaths`)

The icons are white SVG on a 48 grid (24 px on screen), drawn in the Tier 1 line style. `manifest.icons` maps node ids to files. The ids are the design's working names (tier2-design §4.2) until `data/tier2` lands (ZWO-52). Match by name if they differ.

| # | Icon | File |
|---|---|---|
| 1 | Archway with a light in it (the 4 Gateways) | `icon_gateway.svg` |
| 2 | Open book on a reading desk | `icon_scriptorium.svg` |
| 3 | Slanted writing desk with a quill | `icon_lectern.svg` |
| 4 | Drop of light in a double-rimmed lens (Aether Lens; also Aether at node size) | `icon_aether_lens.svg` |
| 5 | Half-dome star chart, three bodies on one sight line | `icon_star_chart.svg` |
| 6 | Two lecterns / three lecterns | `icon_second_lectern.svg`, `icon_third_lectern.svg` |
| 7 | Ink pot with a quill dipped in it and a spark | `icon_ink_well.svg` |
| 8 | Written page with a gilded, studded margin | `icon_gilded_margins.svg` |
| 15 | Basket heaped with light | `icon_abundance.svg` |
| 16 | Round vault door with a three-spoke handle | `icon_deep_vaults.svg` |
| 17 | Rough ore with a star fleck | `icon_astral_ore.svg` |
| 18 | Ingot with a star cut in (Starsilver Ingot, Starsilver Smelting) | `icon_starsilver.svg` |
| 33 | Winding path under a pennant | `icon_hunting_grounds.svg` |
| 34 | Camp tent with a pennant | `icon_hunting_post.svg` |
| 35 | Woven nest with two eggs of light and a feather | `icon_gilded_rookery.svg` |
| 45 | Path to a dotted horizon, star stepping stones | `icon_starpath.svg` |
| 46 | Stone marks: falling star, quill, ringed planet, hand meeting a paw | `icon_stone_starfall.svg`, `icon_stone_ink.svg`, `icon_stone_orrery.svg`, `icon_stone_bond.svg` |
| 47 | Oaths: deep flame in a bowl, steady flame in a dial, quill on a gear, gear with chevrons, lone figure, figure with two creatures, balance on a sealed charter, crown over a coin | `icon_oath_<id>.svg` (`manifest.oaths` names the stone of each) |

## Small icons (`manifest.smallIcons`), line and ingot

- `icons/ui/icon_{aether,ore_astral,ingot_starsilver}_{16,24}.svg`: the same format and use as the Tier 1 set-4 small icons. Starsilver is a bar with a star cut into it and no bevel line (Steel has a bevel line and a glint). Astral Ore is a chunk with a star. Aether is a symmetric drop with a star (Heat is an asymmetric flame). Tints: `.mmg-ico--aether`, `.mmg-ico--starsilver` and `.mmg-ico--ore-astral` in `ui/tier2-ui.css`.
- `lines/line_gateway.png` (+ `.svg`): 64 x 16 tileable strip, the brighter lit line from a Tier 1 stone to its Gateway, with a star bead every 32 screen px. Draw it like the Tier 1 strips (TilingSprite, scale 0.5, sector tint, alpha 0.95). Grow it out from the stone over about 0.8 s when the ring opens.
- `items/item_ingot_starsilver.svg` (+ `.png`): the coloured ingot at 48 px on screen, the same shape as the Tier 1 ingots. It was made early, in this set, because it is the clearest test of the "not Steel at 48 px" rule. The other §5 items come in a later set.

## Checks done

- **In Pixi 8:** the repo's own `pixi.js`. Every new layer loaded as an SVG texture at resolution 2 (no load errors), with sprite tints, on the star-dust background at 100% and 200% zoom. This covered a Tier 1 stone (awakened) with the Gateway line to a Gateway, the aligned Scriptorium, a Familiar (maxed and sleeping), an ability at rank 2, Tier 2 stones next to Tier 1 stones, and the Starsilver ingot next to the Steel one. The game itself cannot show Tier 2 nodes yet: there is no `data/tier2` and no loader.
- **Contact sheet:** every state in its sector tint at 150%. Every icon at 48 and 24 px, in ivory, in the branch tint and in locked grey on the panel colour. Small icons at 16 and 24 px next to the Tier 1 metals. Palette and ingots in colour and in greyscale.
- **No colour alone:** sleeping is dashed with closed eyes. Ranks are filled vs open pips. Tier 2 vs Tier 1 stones differ by size, glyph ring, plinth and two lit rings. Gateways have an arch. Starsilver vs Steel differ by the cut star vs the bevel and glint.
