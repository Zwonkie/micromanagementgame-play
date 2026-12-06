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

---

# Set 2 (ZWO-59): Hunting Grounds and Automation II icons

Set 2 is the art for build steps 2 and 3: the five Hunting Grounds enemies (§8), the travelling Pilgrim (§6), the three ground backdrops, the Rally button and two far-zoom badges (§9), three effects, and node icons #25-32, #36, #37 and #43 (§4). Contact sheet: `preview-set2.html`.

- **Sources:** `art-src/tier2/set2/*.mjs` (enemies, pilgrim, places, ui, effects) and the new entries in `art-src/tier2/icons.mjs`. Build order: `node art-src/tier2/build.mjs` (icons, set-1 files; it now keeps the set-2 manifest keys), then `node art-src/tier2/build-set2.mjs` (needs `PLAYWRIGHT_CORE`, optionally `CHROMIUM`; `--svg-only` skips the PNG / JPEG exports), then `node art-src/tier2/preview-set2.mjs`.
- **Manifest keys:** `sprites`, `backdrops`, `rallyButton`, `farBadges`, `effects`, plus the new ids in `icons`. Paths are relative to `art/tier2/`.

## Enemies and the travelling Pilgrim (`manifest.sprites`)

The same format as Tier 1 `sprites` (2x PNG sheets, rows per animation, `anchor` on the floor). Keys are the enemy ids in `data/tier2/combat.json`.

| Id | Frame (file px) | Animations | Look |
|---|---|---|---|
| `ash_imp` | 192 x 192 | idle 4, attack 4, death 4 | The Tier 1 Imp under a coat of ash (all mid tones greyed, only the cracks, eyes and mouth stay hot), with ragged ash wings it did not have before, and falling ash. |
| `cherub` | 128 x 128 | idle 4, attack 4, death 4 | A small faceted dart of gold pointing left, two pairs of wing blades swept up and back, one thin tilted ring. Bright core and a bold outline, so ten stay readable (checked on the Rookery backdrop). |
| `bulwark_archon` | 320 x 384 | idle 4, attack 4 (shield bash), death 4 | A walking wall: five overlapping gold bands, a visor slit of light, a palisade of three blade points, a hanging shield plate, stubby plated legs, one slow ring round its waist. Death: the bands slide apart. |
| `chorister` | 256 x 320 | idle 4, **heal 4**, attack 4, death 4 | A floating robed figure of facets. A pointed hood round a smooth mask with no eyes, only an open round mouth of light. A fan of light pipes on its back. Heal: arms up, light rising. Attack: a lance of light from the mouth. |
| `abyssal_executioner` | 512 x 512, one file per animation | idle 6, attack 6, **windup 8**, death 8 | Huge, hooded, cracked bare arms with bracers, a great cleaver blade with no crossguard. `windup` is the tell: the blade rises over the hood and its edge heats from ember to white for 3 frames, then falls (impact on frame 6). |
| `pilgrim_travel` | 256 x 256 | walk 6 (loop) | The Tier 1 Pilgrim rig walking with a pack, a bedroll, a star lantern and a walking staff. One sheet, no weapon overlay. |

## Backdrops (`manifest.backdrops`)

`places/bg_ground_<ground id>.jpg`, 960 x 360 (480 x 180 in the Hunting Post window). It is the Tier 1 arena at half size with the layout halved (`groundY`, `pilgrimX`, `foeX`, `bossX`), so a ground fight can use the arena sprite rules at half scale. The band where fighters stand is kept dim.

- **Gilded Rookery:** rock spires with glowing nests on top, faint feathers drifting.
- **Bastion Steps:** a golden stair climbing between two fortified walls and towers.
- **Weeping Cloister:** a row of round arches with drops of light falling under them.

## Rally button and far-zoom badges

- `ui/rally/ui_rally_{ready,cooling,queued,disabled}.svg`, 240 x 80 (120 x 40 on screen), plus `ui_rally_fill.svg` for the cooldown fill and `rally.css` (class `.mmg-rally`). The game writes the label. The states differ by border and horn, not only colour: **ready** has a solid gold border, a glow and a lit horn with rays. **Cooling** has a plain lilac border, an outline horn and the fill. **Queued** has a double border, a soft pulse and a skip mark (two chevrons), with the label "Next travel skipped". **Disabled** has a dashed border and a dashed horn.
- `ui/badges/badge_rally_ready.svg` (round seal with the horn) and `badge_expedition_losing.svg` (hanging pennant with two down chevrons), 64 x 64 (32 on screen). They differ by outline as well as mark.

## Effects (`manifest.effects`)

- `rally` (512 x 128 strip, 10 frames): a pulse from the Post that runs along the travel line and flashes at the run. Anchor at the Post end, rotate along the line, scale x = line length / 440.
- `chorister_beam` (512 x 128 strip, 8 frames): a beam from the Chorister's mouth to the healed ally, with heal-green motes and a bloom on the ally.
- `executioner_windup` (256 x 256, 10 frames, on the Pilgrim's feet): an ember ring closes on him and a blade mark drops over him. Frame 8 is the hit, timed to the sprite's `windup`.

## Icons

| # | Icon | File |
|---|---|---|
| 36 | A stair climbing to a crenellated tower, with a light at the top | `icon_bastion_steps.svg` |
| 37 | Two round arches on three columns, with drops of light falling (a colonnade, so it does not read as the Gateway's single arch) | `icon_weeping_cloister.svg` |
| 43 | A hunting horn with two bands and a wide bell, with three short rays of light (no sound shown) | `icon_rally_horn.svg` |
| 25 | A thick book with three page tabs and a star on the cover | `icon_almanac.svg` |
| 26 | A page with a folded corner, a new tab and a spark | `icon_third_page.svg` |
| 27 | The Tier 1 gauge, with its needle on a star | `icon_star_gauges.svg` |
| 28 | The Tier 1 lever, with a star for its knob | `icon_star_levers.svg` |
| 29 | Two meshed gears and a lozenge link (no "&" text) | `icon_twin_gears.svg` |
| 30 | A ledger and a seal stamp, with its mark printed on the page | `icon_order_clerk.svg` |
| 31 | A scroll rolled at both ends, with a list of marked rules | `icon_rule_ledger.svg` |
| 32 | One heavy nine-tooth cog with three bolts | `icon_brass_cogs.svg` |

## Checks done

- **Pixi 8 (the repo's own):** all 33 new files load through `Assets.load` on the Vite dev server with the expected sizes (SVGs at resolution 2). A test scene drew the Rookery backdrop, the travelling Pilgrim and ten Cherubs.
- **Contact sheet:** every frame of every sheet; the three grounds composed with sprites at the arena scale and at the 480 x 180 window size; the Rally states with their labels; the badges at 32 px, 22 px and in greyscale; the icons at 48 and 24 px in ivory, branch tint and locked grey.
- **Avoid list:** there are no cross shapes. The Cherub's wings all sweep one way, and the Executioner's blade has a collar, not a crossguard. There are no rings over heads: the Chorister's heal uses rising strokes, not rings. The horn is a banded hunting horn, not a ram's horn.

---

# Set 3 (ZWO-64): Forge II icons, then the step 4 art

## Part 1: the step 1 icons #19-24 (Forge II)

These replace the placeholders that step 1 still draws. They are in `manifest.icons` under their node ids, written by `build.mjs` like the other icons. Each one stays in the family of the Tier 1 Forge icon it grows from, so the Forge sector reads as one set.

| # | Node id | Icon | Tier 1 relative |
|---|---|---|---|
| 19 | `fourth_hearth` | The hearth house (gable roof) with four flames in a row inside | Second / Third Hearth count furnace mouths; this one counts flames |
| 20 | `twin_crucible` | Two crucibles tipped towards each other, two streams meeting in one mould | Crucible |
| 21 | `white_coals` | One coal lump burning white through (filled core inside the outline), two heat lines, a spark | Hotter Coals has two outline lumps and three heat lines |
| 22 | `quickflux` | The crucible pouring a drop, with speed lines behind it | Crucible, Flux (the drop) |
| 23 | `caravan_roads` | A covered wagon (hooped canopy, two wheels, a draw pole) on a dashed road | Ore Cart, Wider Trade |
| 24 | `silver_tongue` | A speech bubble with a coin in it and a silver glint (no text) | Haggler (the coin) |

## Part 2: the step 4 icons (#9-12, #38-42, #44)

`manifest.icons` keys are the node ids. The four abilities sit on the Tier 1 `ability` diamond with the set-1 rank pips. The Familiar head icons are also the marks used on the Familiar post card.

| # | Node id | Icon |
|---|---|---|
| 9 | `sunder` | A shield plate split down a jagged crack, the two halves knocked apart, two shards |
| 10 | `warding_veil` | A figure inside a closed oval veil of light, with a dashed outer layer (an oval round the whole body: not an arch, not a halo) |
| 11 | `hallowed_brand` | An open palm with a burning seal on it (a lozenge in a ring) and a flame leaving it |
| 12 | `soul_siphon` | A spiral drawing light inward to a bright core, motes pulled along its outer arm |
| 38 | `stances` | Three marks in a triangle round a lozenge: a blade held up (short collar, no crossguard), a shield, wind strokes |
| 39 | `summoning_circle` | A double ring with six different carved marks between the rims, a spark at its heart (no pentagram, no hexagram) |
| 40 | `cinder_pup`, `aegis_wisp`, `gloam_crow`, `censer_moth` | Head marks (`icon_familiar_<id>.svg`): a pup in profile with a floppy ear and an ember crack; a flame inside a tall tilted ring round its whole body; a crow's head with a long beak, a ringed eye and a smoke ruff; a moth from above (angular fore wings, small hind wings, a smoke curl) |
| 41 | `third_binding` | Two closed rings and a third outer one still being drawn, a spark at its pen point |
| 42 | `astral_anvil` | The Tier 1 anvil with a star over it |
| 44 | `hallowed_might`, `hallowed_vigour`, `hallowed_ward`, `hallowed_haste` | The Tier 1 Might, Vitality, Guard and Swiftness icons, shrunk to the lower left, with a star at the top right |

**Small Stance icons** (`manifest.stanceIcons`, keys = stance ids): `icons/ui/icon_stance_{zealot,bulwark,tempest}_20.svg`, 20 px on screen (40 px files on the 24 grid of the small icons). A blade with two forward strokes, a shield planted on a ground line, three wind strokes. Written by `build-set3.mjs`.

## Part 3: the four Familiars (§7, `manifest.familiars`)

Sources: `art-src/tier2/set3/familiars.mjs`, written by `build-set3.mjs` (after `build.mjs`). Keys are the familiar ids in `data/tier2/combat.json`.

- **Sheets:** `familiars/fam_<id>.png`, 192 x 192 frames (96 on screen), ground at 180, anchor `[0.5, 0.938]`. Rows: `idle` 4 (loop), `act` 4 (once per combat tick), `sleep` 2 (loop at 2 fps, upkeep unpaid). They face **right**, like the Pilgrim, and stand behind him.
- **Portraits:** `familiars/fam_<id>_portrait.svg` and `_portrait_asleep.svg` (256 file px, shown at 128; PNG exports at 512). Opaque, on a dark violet ground in a ring of Bond-violet ticks, with the Pilgrim portrait's gold frame line.

| Id | Look | `act` |
|---|---|---|
| `cinder_pup` | A small dog of cracked stone with ember in the cracks, a floppy ear, a round friendly eye, a flame at the tip of its wagging tail | It barks a fan of embers (hits all) |
| `aegis_wisp` | A floating flame of ivory light, no face, inside one thin tilted ring round its whole body; a bead of light runs round the ring | It gathers, the ring flares wide, a shield pulse leaves it forwards |
| `gloam_crow` | A crow of dark smoke-feathers that fray into smoke, an ember eye, a long sharp beak with a hot edge | Wings up, a lunge and a peck with an ember streak (front foe) |
| `censer_moth` | A pale gold moth: angular fore wings, small hind wings, a row of small lozenges on each wing (not eye-spots), feathered antennae, a trail of soft smoke from its tail | A hard wingbeat casts gold dust forwards (front foe) |

**One family, two factions.** Faction rules are the Tier 1 ones (demons ember and smoke, angels gold light and no face), but all four carry a faint **Bond-violet rim light**, so a Familiar never reads as an enemy of its faction.

**Asleep reads without colour:** eyes shut (or the light banked low on the ground), lying or settled down, the glow dimmed, and three small violet motes drifting up over it (no letters). The asleep portrait adds a dashed ring.

## Part 4: Astral gear, casts, auras, the post card, the badge and the step-4 effects

Sources: `art-src/tier2/set3/gear.mjs`, `fx.mjs`, `ui.mjs`, written by `build-set3.mjs`. Contact sheet: `preview-set3.html` (`node art-src/tier2/preview-set3.mjs`). `build.mjs` now keeps the item keys that later sets add to `manifest.items`.

### Astral gear (`manifest.items`, `manifest.pilgrimOverlays`)

- `items/item_astral_{glaive,plate,crown}.svg` (+ `.png`), 192 px (96 on screen), the same ground ellipse as the Tier 1 items.
- **Starsilver vs Steel by shape, not only colour:** Steel is polished curves, sheen bands and fine engraving. Starsilver is **faceted planes** (a light and a dark half on every part), a **star cut right through** the main plate, and a faint starfield of specks. In greyscale the three Astral items still differ from the Steel ones (see the contact sheet).
- **Astral Glaive:** a long leaf blade of two facets with a star cut through it, a violet-white gem in the socket, two prongs swept *down* along the shaft (no crossguard), a mote that floats off the tip. Its swing trail sheds small stars.
- **Astral Plate:** an angular cuirass of facets, stepped shard shoulder plates, a star cut through the chest boss.
- **Astral Crown:** a circlet seen in three-quarter view (an object, not a halo, and not on a head), five tines rising from its front rim, three small gems, a star held over the front.
- `char/char_pilgrim_weapon_astral.png`: the weapon overlay on the Tier 1 Pilgrim grid (same 6 rows, frames and anchor as `char_pilgrim_body.png`). Pick it for `astral_glaive` (prefix `astral`).

### Casts and Stance auras (`manifest.pilgrimCast`, `manifest.stanceAuras`, `effects.cast`)

- **One cast pose** for all three autocast abilities (the brief allowed this): he plants his feet, lifts the weapon and thrusts the open far hand forward. `char/char_pilgrim_cast_body.png` plus one cast overlay per weapon (`char_pilgrim_cast_weapon_{staff,copper,iron,steel,astral}.png`), 6 frames.
- `fx/fx_cast.png`: one row per ability, on the same grid and frame index. Each has its own colour **and** shape: **Sunder** ivory and cold lilac, a jagged bolt and angular shards; **Warding Veil** ivory and gold, one smooth oval line rising round him; **Hallowed Brand** a white-gold seal (a lozenge in a ring) that flies off the palm as a burning disc.
- `fx/fx_stance_auras.png`: 4-frame loops behind the body, alpha 0.85, subtle. **Zealot:** a forward-leaning red-brown glow with forward strokes. **Bulwark:** a planted steel-grey glow with a ground ring and two still side posts. **Tempest:** wind lines circling him. They differ by shape, not only colour.

### Effects (`manifest.effects`)

| Key | Frames | Where |
|---|---|---|
| `familiar_bind` | 10 | Tree: on the Familiar node when it is bound. A violet ring draws itself, six marks light in turn, the centre flares and closes. |
| `familiar_wake` | 8 | On the Familiar sprite (its feet) when the upkeep is paid again: the sleep motes rise and burst, a ring runs out on the ground, a flash at head height. |
| `sunder_crack` | 8 | On the foe hit by Sunder: a plate of light cracks down the middle (the icon's broken plate) and falls apart in shards. |
| `veil` | on 6, hold 4 (loop), break 8 | On the Pilgrim: the shell rises from his feet, shimmers while it lasts, cracks and falls away in shards. |
| `brand` | stamp 6, burn 4 (loop) | On every foe Brand hits: the seal slams on and flares, then small white-gold flames burn round it. |

### Familiar post card and badge (`manifest.familiarCard`, `farBadges.familiar_asleep`)

- `ui/familiar/ui_familiar_card.svg` and `_asleep.svg`, 560 x 128 (280 x 64 on screen), with slots for the portrait, name, post mark and text, and five Bond pips (`ui_bond_pip_on.svg` / `_off.svg`: filled vs open lozenges). Asleep differs by a dashed border, a dim plate and a baked-in closed-eye mark.
- Marks (20 px, white, tint them): `icons/ui/icon_post_station_20.svg` (an anvil on its block), `icon_post_pilgrim_20.svg` (the walking figure with a staff), `icon_asleep_20.svg` (the closed eye).
- `ui/badges/badge_familiar_asleep.svg` (64, shown at 32): a **dashed diamond** (the Familiar node's shape) with a closed eye and three violet motes, so it differs from the round Rally seal and the losing pennant by outline.

## Checks done (set 3)

- **Every file in the manifest** (170, Tier 2 sets 1-3) exists and decodes in headless Chromium at the size the manifest gives (`sheetSize` matches for every sheet).
- **Contact sheet** (`preview-set3.html`): every icon at 48 and 24 px in ivory, sector tint and locked grey; every frame of every new sheet; the Astral overlay over every Tier 1 body row; the cast with each weapon; the auras behind the body; the Veil on the Pilgrim; a scene on the Bastion Steps backdrop at the arena scale; four post cards filled in the way the game would; the badges at 32, 22 px and in greyscale; the Astral gear next to Steel in colour and greyscale.
- The game cannot show any step 4 art yet (step 4 is not built). The Astral overlay and cast sheets share the Tier 1 Pilgrim grid, so they line up with the body frame for frame (checked in the contact sheet).
- **Avoid list:** no crossguards (the Glaive's prongs sweep down along the shaft), no halo (the Crown is an object in perspective; the Wisp's ring goes round its whole body), no pentagram or hexagram (the Summoning Circle has six *different* marks between two rings), no crescent moon on the sleep marks (closed eyes and motes instead), no eye-spots on the Moth (lozenges).

---

# Set 4 (ZWO-70): step 5, the custom UI and the Second Trial

Set 4 is the art for build step 5: icons #13 and #14, the two Arbiters (§8), the Second Trial arena, the docked panel strip, the Astrolabe widget frame, "Tier 2 complete", the lines of light when the Altar wakes (§9), and the last §9 effects. Contact sheet: `preview-set4.html`.

- **Sources:** `art-src/tier2/set4/*.mjs` (arbiters, places, ui, tier, fx) and two new entries in `art-src/tier2/icons.mjs`. Build order for the whole Tier 2 set: `build.mjs`, `build-set2.mjs`, `build-set3.mjs`, `build-set4.mjs` (sets 2-4 need `PLAYWRIGHT_CORE`, optionally `CHROMIUM`; `--svg-only` skips the raster exports), then `node art-src/tier2/preview-set4.mjs`. `build.mjs` now also keeps the `lines` and `ui` keys that later sets add.
- **New manifest keys:** `arena2`, `dock`, `astrolabe`, `tierComplete2`. **Added to existing keys:** `icons` (`dock`, `astrolabe`), `sprites` (`seraph_arbiter`, `abyss_arbiter`), `lines` (`altar_wake`), `effects` (`stone2_ignite`, `oath_sworn`, `gateway_open`, `aether_write`, `alignment_start`, `altar_wake`, `light_head`). Nothing earlier was renamed or removed.

## Icons #13-16

| # | Node id | Icon |
|---|---|---|
| 13 | `dock` | A panel (title band, two lines) snapped flat against a thick screen edge, two chevrons behind it |
| 14 | `astrolabe` | A ring on a hanging loop, a dotted scale inside, a small off-centre ring with a star, one pointer through a pin (no spokes) |
| 15, 16 | `abundance`, `deep_vaults` | Already in set 1; checked complete (48 / 24 px, tinted, locked) |

Small marks (20 px, 40 px files, white): `icons/ui/icon_node_link_20.svg` (the Astrolabe widget's link: a node in four viewfinder corners) and `icons/ui/icon_astrolabe_20.svg` (for the title of a custom panel).

## The Twin Arbiters (`manifest.sprites`)

Same format as the Executioner: 512 x 512 frames (256 on screen), one file per animation, 4 columns, ground 492, facing left. Keys are the enemy ids in `data/tier2/combat.json`.

| Id | Animations | Look |
|---|---|---|
| `seraph_arbiter` | idle 6, attack 6, **heal 6**, death 8 | A faceless spindle of gold plates (light and dark halves, chevron seams, a bright core), a smooth mask with no features. Its one pair of wings droops outward like the beam of a balance, and a pan of light hangs on three threads from each wing tip. A ring turns round its waist. It floats over a pool of light. Idle tips the balance; attack lances light from its core while the front pan tips; heal lifts both pans level and sends up strokes of light; death: the threads snap, the pans fall, the body splits and rises as motes. |
| `abyss_arbiter` | idle 6, attack 6, **windup 8**, death 8 | Its dark twin: hunched cracked obsidian with ember seams, one long horn and one snapped stump, one ember eye. One huge arm swings a burning iron pan on a chain; the other side is a broken wing with a snapped chain where its second pan hung. `windup` is the big hit (`abyssal_blow`): the pan goes up over its shoulder while the fire heats to white (warning glow), swings on frame 5 and lands on frame 6, the same timing as the Executioner, so `executioner_windup` can play on the Pilgrim with it. Its normal `attack` is a low sideways swing with no raise and no white heat. |

Not the Seraph Herald: no eyes anywhere, one pair of wings, no crown of rays.

## Places and panels

- **Second Trial arena** (`arena2`): `places/arena_trial2.jpg`, 1920 x 720, the same layout as Tier 1's `arena` (all positions unchanged), so only the file changes for `trial_2`. A higher ritual circle on a two-tier dais, two carved tick rings in the floor (the Tier 2 stone's second ring), four lit Tier 2 stones behind it, gold light from the upper left and ember red from the upper right meeting in a white seam over the centre. `bossX2` places the two Arbiters of wave 6.
- **Docked panel strip** (`dock`): `ui/dock/ui_dock_strip_{left,top,bottom}.svg` (9-slice, 96 px files, slice 32, border 16 css px, centre filled), a `target` look per edge for "a dragged panel will snap here", and a 32 px snap mark per edge (the Dock icon's chevrons pointing at the edge). CSS: `ui/dock/dock.css`. The strip has a dark rail on the screen side with a gold line and lozenge finials, and a faint dotted inner edge.
- **Astrolabe widget frame** (`astrolabe`): `ui/astrolabe/ui_widget_frame.svg`, `_hover.svg` (also for dragging in the editor) and `ui_widget_slot_empty.svg` (dashed, an unfilled place). 9-slice, 96 px files, slice 32 (16 css px corners), gold corner brackets, and a round plate baked into the top-right corner where the node-link mark sits as a button. CSS: `ui/astrolabe/astrolabe.css`.

## Tier 2 complete (`tierComplete2`)

- `fx/fx_tier3_ring.svg` (+ `_lines.svg`, `_nodes.svg`, and a 2048 px PNG): a dim ring of 32 nodes, 22 cells from The Vow, outside the Tier 2 ring, with four keys rooted to the four Tier 2 stones and a dial with two tick rings (Tier 1's ring has one). World space, no transforms: it loads as a Pixi GraphicsContext like the Tier 1 ring. The growing nodes reuse Tier 1's sprout sheet (same node types). The manifest has the node list, roots and a timeline.
- `ui/ui_tier2_complete_crest.svg` (480 x 160, shown at 240 x 80): the pop-up header, a sibling of Tier 1's. The lit Tier 2 ring with a lit Tier 2 stone (two floating rings) and, outside it, the dim Tier 3 ring.

## The Altar wakes

`lines/line_altar_wake.png` (+ `.svg`, 64 x 16, tileable, white: tint it) runs from each Tier 2 stone to the Altar. Its bead is a lozenge (the Gateway line's is a star). `effects.light_head` rides each growing tip, and `effects.altar_wake` plays on the Altar when the four lines arrive. `effects.altar_wake.sequence` has the timing.

## Effects (`manifest.effects`)

Tree effects are centred on their node at world scale 0.5, like the node layers. Colours are baked in (not tinted). Each one has a `reduceMotion` entry.

| Key | Cell / frames | What |
|---|---|---|
| `stone2_ignite` | 320 / 12 | A Tier 2 stone lights. The outline traces itself, a column of light rises, the twelve glyphs light in turn, a shock ring runs out, and two rings float up to the lit stone's own two rings. Bigger than any Tier 1 moment. |
| `oath_sworn` | 256 / 10 | A seal of light sinks into a Tier 1 stone, the outline flashes, the inner glow wakes and the star forms. It ends on the set-1 `ritualAwakened` overlay. |
| `gateway_open` | 256 / 10 | The arch traces in light, two leaves of light part inside the hexagon, and a star stands in the opening. |
| `aether_write` | 256 / 8 | At a lectern: a teal pen-stroke writes a short line, and a drop of Aether lifts off and sparkles. |
| `alignment_start` | 256 / 10 | On the Scriptorium: three bodies slide onto one sight line and flash, then the countdown track draws itself clockwise from the top. It ends on the set-1 `keyAligned` ring (r 64). |
| `altar_wake` | 256 / 12 | On the Altar: four streaks converge, a gold flash, a square and a ring of light run out. |
| `light_head` | 128 / 4 (loop) | The bright tip of a growing Altar line. |

## Checks done (set 4)

- **Every file in the manifest** (213 entries: 209 images and 4 CSS files, Tier 2 sets 1-4) exists and decodes in headless Chromium. Every sheet with a `sheetSize`, the arena, and the ring SVG and PNG decode at the size the manifest gives.
- **Pixi 8 (the repo's own) on the Vite dev server:** all set-4 PNGs and SVGs load through `Assets.load` at their sizes. The three ring SVGs load with `parseAsGraphicsContext` (bounds ±2327 world px, as designed). A test scene drew the arena with both Arbiters, the six tree effects and the tinted Altar line.
- **Markup check:** all 163 SVG sources (every written SVG and every set-4 sheet source) have no repeated attributes, NaN or undefined values. One duplicate `stroke-dasharray` had blanked the Alignment sheet; it is fixed.
- **Contact sheet:** icons at 48 and 24 px (ivory, hub tint, locked) and on their nodes; wave 6 on the new arena at the arena scale (idle, heal + wind-up, attack + impact); every Arbiter frame; each tree effect over its real node; the Altar lines on a small map with one head still growing; the strip in five tints next to the Gateway line; the ring overlay and a close-up; both crests in a pop-up; a mock screen with left, top (target) and bottom dock strips and two custom panels of widgets.
- The game cannot show step 5 yet (step 5 is not built).
- **Avoid list:** the Seraph's wings droop 30° or more and there is nothing above its head, so the figure never makes a cross. The Seraph has no eyes and no halo; its ring goes round its waist. The Astrolabe has one pointer and no spokes. The link mark uses viewfinder corners, because an arrow leaving a ring reads as a real-world sign. The Altar burst is a square and a ring, not rays.
