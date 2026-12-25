# Changelog

All notable changes to this unofficial Marrow port of Construction Wand are documented here.

## 2026-12-26 v0.0.2

### Highlights

Bundles common `c:*` item tags automatically in standalone builds so all wand and core crafting recipes and recipe-unlock advancements work without passing `--include-c-tags`.

### Crafting and Packaging

#### Bug fixes

- Enabled `include_c_tags: true` in `marrow.blood` so standalone `marrow fuse` and registry `.clot` builds include the common `c:*` tags used by wand and core recipes and advancements (`#c:rods/wooden`, `#c:ingots/iron`, `#c:ingots/gold`, `#c:gems/diamond`, `#c:storage_blocks/diamond`, `#c:nether_stars`, `#c:feathers`, and `#c:glass_panes`).

#### Improvements

- Bumped the minimum Marrow SDK constraint to `^0.3.8` for compatibility with Marrow `v0.3.9`.

## 2026-12-25 v0.0.1

### Highlights

Initial standalone Marrow pre-release of Construction Wand, an unofficial Blood port of `Theta-Dev/ConstructionWand` `2.12` (MIT, commit `15089d96dd04c26b9110b44388a6133598d744d7`) for unmodified vanilla Minecraft `26.4.1`. All 93 applicable upstream features are complete (`PARITY.md`), with 3 Forge-only optional integrations marked not applicable. Requires Marrow `v0.3.8+` (post-`v0.3.7` snapshot `47465913+`, `SDK_SCHEMA_HASH=0x820F30BED43AFD52`).

### Wands, Cores, and Crafting

#### Improvements

- Added Stone, Iron, Diamond, and fireproof Infinity Wands with upstream `ConfigServer` defaults (`9 / 27 / 128 / 1024` block limits, `2048` for Creative Infinity, `131 / 250 / 1561 / unbreakable` durability, and `0 / 2 / 8 / 16` Angel Core distances).
- Added Angel Core (behind-block and mid-air placement with `fallDistance > 10` guard) and Destruction Core (exposed-face block voiding with Undo restore, `0 / 9 / 25 / 81` limits).
- Added the dynamic `constructionwand:dynamic/wand_upgrade` crafting recipe to install cores onto upgradeable wands while rejecting Stone Wands and duplicate cores and preserving damage, enchantments, custom names, and wand options.
- Added anvil repairability using vanilla `#minecraft:{stone,iron,diamond}_tool_materials` tags, `#minecraft:enchantable/durability` support, and per-block Survival durability damage (including Unbreaking and clean mid-batch breaks).
- Placed all four wands in `minecraft:tools_and_utilities` (after Netherite Hoe) and both cores in `minecraft:ingredients` (after Nether Star), along with all 6 recipe-unlock advancements and the `constructionwand:use_wand` custom statistic.
- Adapted the four wand crafting recipes to the horizontal `["##X"]` pattern (same 2 wooden rods + 1 tier material cost) so they do not collide with Minecraft `26.4.1` vanilla spear recipes.

### Building, Containers, and Undo

#### Improvements

- Added Construction Core 8-neighbor BFS placement with `Restriction` locks, `Direction` (`Target` and `Player`), `Replacement`, `Matching` (`Exact`, `Similar`, `Any`), `Random` hotbar/offhand pooling, and offhand block override without vanilla offhand fallthrough.
- Added full directional placement for logs, stairs, and slabs using vanilla placement states and exact hit offsets, plus world-border, spawn-protection, and living-entity collision checks.
- Added automatic block pulling from all 17 shulker box variants and all 17 bundle variants in upstream take order, preserving custom names and unrelated items and skipping unopened loot-table containers.
- Added per-player multi-step Undo (default 3 operations, cleared on logout) with inventory refund, overflow item drops, and all-or-nothing Destruction Core restore.
- Added block place/break sounds and the chorus-fruit Undo sound.

#### Bug fixes

- Hardened Undo against item duplication by requiring an exact block match, skipping single slabs merged into double slabs, and never refunding Creative-placed blocks after switching to Survival.
- Protected unbreakable blocks and block entities (such as chests) from Destruction Core removal in all game modes.

### UI, Rendering, and Localization

#### Improvements

- Added 3D `VoxelShape` wireframe previews with zero-allocation cached rendering, vanilla block-outline suppression, X-ray behind-block previews for Angel Core, red previews for Destruction Core, and green previews for Undo.
- Added the pixel-snapped dark-slate Wand Options screen (`ScreenWand`), default and Shift-expanded wand tooltips, core tooltips, translatable JSON actionbar messages, and a rebindable `OPTKEY` entry in Controls (default Left Ctrl).
- Added tinted core gem overlays on held and inventory wands (`0xE9B115` Angel, `0xFF0000` Destruction) and a 128x128 mod icon.
- Preserved all 9 upstream localizations (`de_de`, `en_us`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `sv_se`, `tr_tr`, `zh_cn`) with 63 keys each, and verified layouts at both `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`).

### Attribution

- Thanks to ThetaDev and the upstream Construction Wand contributors and translators for the original MIT-licensed mod.
