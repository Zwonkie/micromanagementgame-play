# Tabletop-Tree slice art (ZWO-107)

Art for the 2-branch Tabletop-Tree vertical slice, from slice-spec §5.5 (ZWO-100). **Art only. This set is not wired into code.** `manifest.json` gives every file with its size, where it goes, layer and state rules. The engineer matches files by the manifest keys.

- **Style:** "Celestial ritual" (art brief, tier3-art-needs "Rules for every set"). There are no new palette colours. Gold means good, chosen or Secured. Blood/pilgrim red means danger or Corruption. Locked grey `#8C82AC` means off or Routed. Branch tints are used only on branch things (hub `#E8D9A8`, East `#F0A040`, South `#6FE3D2`).
- **Scale:** drawn at 2x, as in Tiers 1-3. Show at 0.5 scale. Node overlays are centred on the node.
- **Reused, not redrawn:** Tier 1-2 node shapes and icons, the Tier 2 grounds and far badges, the 5 enemy sprites, the Alert Pill and jump buttons (`art/tier3/ui/helpbar`), and the `fx_*` effects.
- **No colour alone:** each state also reads apart by shape or mark. Checked in greyscale (`preview.html` shows a greyscale copy beside each row).
- **Sources:** `art-src/slice/parts.mjs` (the drawings) and `build.mjs` (writes the files and `manifest.json`). `preview.mjs` writes `preview.html`; `--png out.png [--grey]` also renders a still sheet with resvg (`RESVG=/path/to/@resvg/resvg-js/index.js`).

```
node art-src/slice/build.mjs && node art-src/slice/preview.mjs
```

## Files (60 SVG)

| # | Item | Files | Use |
|---|---|---|---|
| 1 | Rampart icon | `icons/icon_rampart.svg` | 48 grid, white. Tint like any Tier 1 icon (hub). Suggested node type: Tier 1 `utility` (120). |
| 2 | Camp badges | `badges/badge_camp_east.svg`, `badges/badge_camp_east_freed.svg`, `badges/badge_camp_south.svg`, `badges/badge_camp_south_freed.svg` | 64 file, 32 px, top-right of the camp node (like the far badges). The outline is a palisade tent. `held` has a blood border and palisade stakes. `_freed` has a gold border, an ivory mark and a star on the roof. East (Cinder Ridge, Ashen Pass, and the Altar until it gets its own) shows twin peaks with an ember. South (Weeping Cloister, Gilded Rookery) shows an arch with a falling drop. |
| 3 | Class tokens + Routed | `tokens/token_militia.svg`, `tokens/token_militia_routed.svg`, `tokens/token_shieldwall.svg`, `tokens/token_shieldwall_routed.svg`, `tokens/token_mage.svg`, `tokens/token_mage_routed.svg`, `tokens/token_routed_overlay.svg` | 64 file, 32 px unit pips. Each class has its own outline and mark: Militia is round with a pitchfork, Shieldwall is a shield with three shields in a row, Mage is a lozenge with a star staff. `_routed` is the same token in grey with a crack and a red seal with a falling arrow. Alternatively, draw the normal token at alpha 0.5 and put `token_routed_overlay` over it. |
| 4 | Fog veil | `nodes/fog_veil_96.svg`, `nodes/fog_veil_120.svg`, `nodes/fog_veil_144.svg` | Pick the file by node canvas (96 / 120 / 144). It hides the node: a mist disc with wisps and three faint dots. Fade it out when the camp is freed. |
| 5 | Corruption + countdown | `nodes/corruption_96.svg`, `nodes/corruption_120.svg`, `nodes/corruption_144.svg`, `nodes/pip_corruption_3.svg`, `nodes/pip_corruption_2.svg`, `nodes/pip_corruption_1.svg` | The overlay goes over the state layer and under the icon: thorned veins creep in from the rim and leave the icon clear. The pip is 48 file, 24 px, at the node's bottom-right. File N = N waves left. Lit segments show the waves left and the numeral is drawn. At 1 the seal grows thorns. |
| 6 | Secured rim | `nodes/secured_rim_96.svg`, `nodes/secured_rim_120.svg`, `nodes/secured_rim_144.svg`, `badges/badge_secured.svg` | A solid gold double ring with four small shields on the diagonals. It goes over the state layer and under the icon. The badge (64 / 32 px) is for the branch chip. |
| 7 | Order Card faces | `cards/card_hold_branch.svg`, `cards/card_press_frontier.svg`, `cards/card_regroup_root.svg`, `cards/card_intercept_threat.svg`, `cards/card_selected.svg`, `cards/card_locked.svg` | 192 x 256 file, 96 x 128 px. The game writes the name in the `title` ribbon. Hold Branch and Press Frontier have a dashed socket for the branch chip; Regroup and Intercept have a star there. `card_selected` goes over the squad's chosen card. `card_locked` goes over a card that is not unlocked yet. |
| 8 | Forecast chips | `ui/chip_band_win.svg`, `ui/chip_band_even.svg`, `ui/chip_band_loss.svg`, `ui/mark_band_win.svg`, `ui/mark_band_even.svg`, `ui/mark_band_loss.svg` | 9-slice chip (96 x 48, slice 24, border 12 css px, so 24 px tall) with a 20 px mark, then the label text. There are no numbers. Win has a gold border and rising chevrons. Even has a grey border and a balance beam. Loss has a red double border and falling chevrons. |
| 9 | Dismiss × | `ui/ui_dismiss.svg`, `ui/ui_dismiss_hover.svg` | 32 file, 16 px, top-right of a pip during Plan. Hide it on the last unit. |
| 10 | Sell / Hoard toggle | `ui/toggle_trade_sell.svg`, `ui/toggle_trade_hoard.svg` | 96 x 48 file, 48 x 24 px, under the Trade Post node. A click flips the file. The chosen half is the gold-edged plate: Sell is a coin with an arrow out, Hoard is ingots under a lid. |
| 11 | 1× / 2× speed | `ui/ui_speed_1x.svg`, `ui/ui_speed_2x.svg` | 64 file, 32 px. Show the current speed. 2x has two triangles, two dots and a gold double frame. |
| 12 | March & Clash tokens (ZWO-121) | `tokens/token_enemy_swarm.svg` (44, 22 px), `tokens/token_enemy_armoured.svg` (56, 28 px), `tokens/token_enemy_brute.svg` (72, 36 px), `tokens/squad_banner.svg` (32 x 48, 16 x 24 px) | Raid tokens: blood rim on all; the plate outline tells them apart (swarm round, ash imps; armoured chamfered square, steel helm + shield; brute spiked ring, hooded executioner + axe). The banner is white with a dark outline: tint it with the squad colour; anchor at the pole foot. |
| 13 | March & Clash fx (ZWO-121) | `fx/fx_clash_spark.svg`, `fx/fx_enemy_poof.svg`, `fx/fx_rout_dust.svg` (64, 32 px), `fx/fx_corrupt_burst.svg` (192, 96 px), `fx/fx_breach_crack.svg` (256, 128 px), `fx/fx_camp_freed.svg` (288, 144 px) | Centred one-shots: crossed blades on a gold star; grey-ash puff; low brown dust kick; purple-black blot with tendrils (over a node); red cracks from the centre (over the Root); gold ray burst with a clear centre for the camp badge. |
| 14 | Fly icons (ZWO-121) | `ui/icon_coin_fly.svg`, `ui/icon_astral_fly.svg` | 32 file, 16 px, coloured. New: no coloured top-bar icon existed at this size. |
| 15 | Star Sign icons (ZWO-134) | `signs/icon_sign_vanguard.svg`, `signs/icon_sign_bright_hands.svg`, `signs/icon_sign_old_lore.svg`, `signs/icon_sign_second_banner.svg` | 48 grid, white, on the Tier 3 `node_constellation_*` frames (tint `#F4B8D8` or ivory). Vanguard: spear + swallowtail pennant under a star. Bright Hands: open hand with spark flecks. Old Lore: book with a shield crest. Second Banner: two flags on crossed poles. Purse and Hearth reuse `tier3/icons/icon_dawn_purse.svg` and `icon_kept_hearths.svg`. |
| 16 | Star Signs arc (ZWO-134) | `signs/arc_star_signs.svg` (810 x 1200, 405 x 600 px) | Replaces `ring_star_signs.svg`. Faint dotted open arc Purse → Vanguard → Hearth → Hands → Lore → Banner, glints at each node edge, fading tails at both ends. Top-left at grid (−3.6, −4.3). White, transparent: tint and set alpha. Lines stop 37 css px from each anchor (the frames sit on top). Anchors and order in `manifest.json` → `signs.arc`. |

## Not in this set

- The Altar of Ash (stronghold) has no badge of its own. Use the East camp badge, or ask for one.
- The art is not checked in the running game yet, because the slice mode is not built. Check it when the engineer wires it in. Only resvg renders (colour + greyscale) were checked.
