# Construction Wand Parity Manifest

- **Upstream:** `https://github.com/Theta-Dev/ConstructionWand`
- **Branch / Version:** `1.21` (`2.12`)
- **Pinned commit SHA:** `15089d96dd04c26b9110b44388a6133598d744d7`
- **License:** MIT (`b33b4c37f7c512597db73f83df89cdf4897562d2`)
- **Target:** Standalone Marrow on unmodified vanilla Minecraft `26.4.1` (verified on SDK snapshot `47465913`, `marrow 0.3.7`, `SDK_SCHEMA_HASH=0x820F30BED43AFD52`, `ABI_SCHEMA_HASH=0x85489C13272F9C82`)
- **Status values:** `done`, `n/a` (Forge-only or optional third-party mod not on Marrow). Zero pending and zero blocked items remain.

## Summary Counts

| Surface | Upstream Count | `done` | `blocked` | `n/a` |
|---|---:|---:|---:|---:|
| 1. Blocks | 0 | 0 | 0 | 0 |
| 2. Items & Wand Mechanics | 12 | 12 | 0 | 0 |
| 3. Creative Tabs | 2 (vanilla) | 2 | 0 | 0 |
| 4. Recipes | 7 (6 shaped + 1 special) | 7 | 0 | 0 |
| 5. Data, Tags, Advancements, Stats | 8 (6 adv + 1 tag + 1 stat) | 8 | 0 | 0 |
| 6. Entities / Effects / Fluids / Particles | 0 | 0 | 0 | 0 |
| 7. GUIs, HUDs & Tooltips | 5 | 5 | 0 | 0 |
| 8. Keybinds & Shortcuts | 4 | 4 | 0 | 0 |
| 9. Commands | 0 | 0 | 0 | 0 |
| 10. Config (Server + Client) | 29 keys | 29 | 0 | 0 |
| 11. Networking | 3 packets | 3 | 0 | 0 |
| 12. Visuals & Rendering | 4 | 4 | 0 | 0 |
| 13. Audio | 2 triggers | 2 | 0 | 0 |
| 14. Localization | 9 files (63 keys each) | 9 | 0 | 0 |
| 15. Cross-Mod & Container Interop | 5 | 2 | 0 | 3 |
| 16. Security & Conservation | 6 | 6 | 0 | 0 |
| **Total** | **96** | **93** | **0** | **3** |

## Intentional Minecraft 26.4.1 Adaptations and Hardening

- **Wand crafting shape (`["##X"]`):** Minecraft `26.4.1` defines vanilla `minecraft:{stone,iron,diamond}_spear` with the exact diagonal `["  X", " # ", "#  "]` pattern (and `ShapedRecipe` mirrors horizontally), which shadows upstream's `1.21` diagonal wand recipes. All four wand recipes use the horizontal 3x1 pattern `["##X"]` (2 `#c:rods/wooden` + 1 tier material in a 3x3 crafting table) so both vanilla spears and all four wands remain craftable at the exact upstream ingredient cost.
- **Anti-dupe Undo:** `PlaceSnapshot` requires an exact block-hash match (preventing `grass_block`/`podzol` to `dirt` swap upgrades), skips single slabs that were merged into `type=double`, and tracks a `paid` flag so Creative-placed blocks never refund items after switching to Survival.
- **Destruction Core safety & clarity:** Never removes unbreakable blocks (`hardness < 0`) or block entities (containers) in any mode, and renders its 3D preview in red (`0xFF202088`) to distinguish voiding from placement (`0x00000066`) and Undo (`0x00FF0088`).
- **Angel Core visibility:** Behind-block previews draw with `BEAM_NO_DEPTH` so the target slot behind a solid wall stays readable.
- **Dark-slate `ScreenWand`:** Uses `VanillaTheme.dark()` so colored option values (`§a`, `§6`, `§c`) keep crisp contrast with a hard 1px drop shadow.

## 1. Blocks (0)

Upstream registers zero blocks and zero block entities.

## 2. Items and Wand Mechanics (6 items, 3 cores, 2 suppliers, undo)

| # | Item / Feature | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 2.1 | `constructionwand:stone_wand` | `max_stack=1`, `durability=131`, `limit=9`, `angel=0`, `destruction=0`, `upgradeable=false`, repair `#minecraft:stone_tool_materials`, `isCorrectToolForDrops=false`, anvil-enchantable (`#minecraft:enchantable/durability`) | `done` | Registered in `defs.blood` with `set_item_repairable`, `ITEM_CONSUME_USE_ON_CLIENT \| ITEM_CONSUME_USE_CLIENT`, `enchantable/durability` tag, and synchronous `WorldWrite.damage_player_item`. |
| 2.2 | `constructionwand:iron_wand` | `max_stack=1`, `durability=250`, `limit=27`, `angel=2`, `destruction=9`, `upgradeable=true`, repair `#minecraft:iron_tool_materials` | `done` | Registered with `set_item_repairable`, `damage_player_item`, and `wand_upgrade` `.CraftEval` support. |
| 2.3 | `constructionwand:diamond_wand` | `max_stack=1`, `durability=1561`, `limit=128`, `angel=8`, `destruction=25`, `upgradeable=true`, repair `#minecraft:diamond_tool_materials` | `done` | Registered with `set_item_repairable`, `damage_player_item`, and `wand_upgrade` `.CraftEval` support; verified live with anvil repair and Unbreaking III. |
| 2.4 | `constructionwand:infinity_wand` | `max_stack=1`, unbreakable, `fireResistant` (`ITEM_FIREPROOF`), `limit=1024` (`2048` Creative), `angel=16`, `destruction=81`, `upgradeable=true` | `done` | Registered with `ITEM_FIREPROOF`, `durability=0`, and `wand_upgrade` `.CraftEval` support. |
| 2.5 | `constructionwand:core_angel` | `max_stack=1`, color `0xE9B115`, `ActionAngel` | `done` | Registered with live `.ItemTooltip` and `wand_upgrade` recipe. |
| 2.6 | `constructionwand:core_destruction` | `max_stack=1`, color `0xFF0000`, `ActionDestruction` | `done` | Registered with live `.ItemTooltip` and `wand_upgrade` recipe. |
| 2.7 | `WandOptions` & sibling component preservation | `cores` (ordered, `default` at 0), `lock` (`nolock`), `direction` (`target`), `replace` (`true`), `match` (`similar`), `random` (`false`) | `done` | Uses `WorldRead.component_read` + `write_wand_options_to_mcp1` + `WorldWrite.component_merge(0, ...)` for lossless preservation of damage, enchantments, and custom names across upgrades, option changes, and save/reload, cleanly clearing `minecraft:custom_model_data` without tombstones. |
| 2.8 | `ActionConstruction` + `PlaceSnapshot` | 8-neighbor BFS, `lock`, `match`, `replace`, `TARGET` prop copy (`facing`, `rotation`, `axis`, `half`, `shape`, `type != double`), `PLAYER` `getStateForPlacement`, `canSurvive`, `setPlacedBy`, `BlockItem` mapping, TE blacklist/whitelist | `done` | Wired to `Core.event_hit`, `item_to_block`, `block_to_item`, `block_placement_state`, and `WorldWrite.place_block_as`; verified live on logs, stairs, and top/bottom slabs. |
| 2.9 | `SupplierInventory` & `SupplierRandom` + offhand override | Offhand `BlockItem` override; `Similar`/`Any` replacement supply; `RandomPool` weighted by hotbar+offhand slots; take order: main loose -> main containers -> hotbar+offhand containers -> hotbar+offhand loose | `done` | Exact supplier and take order; `ITEM_CONSUME_USE_ON_CLIENT \| ITEM_CONSUME_USE_CLIENT` prevents vanilla offhand fallthrough. |
| 2.10 | `ActionAngel` | Behind-block step `1..=limit` opposite clicked face; mid-air `entityPositionVec + lookAngle * 2` (`Math.round`); reject if `!creative && !AngelFalling && fallDistance > 10` | `done` | Wired to `WorldRead.player_fall_distance`; verified behind-block and mid-air live and `fallDistance > 10` rejection in `wand_tests.blood`. |
| 2.11 | `ActionDestruction` + `DestroySnapshot` | 8-neighbor BFS on clicked face, `isBlockPermeable(pos + breakFace)`, voids blocks, no drops, restores on Undo when all targets empty/replaceable and entity-free | `done` | Protects `hardness < 0` (bedrock/unbreakable) and `BLOCK_ENTITY` (containers) from destruction and NBT loss; verified live with adjacent chest and bedrock. |
| 2.12 | `UndoHistory` | Per-player (UUID), max `UndoHistory` (default 3), cleared on logout, same-dim, `withinRange` (`dist_sq < 9`), `PlaceSnapshot` refunds to inv + drops overflow, no durability refund, `DestroySnapshot` restores all-or-nothing | `done` | Anti-dupe hardened (exact block match, single-to-double slab guard, `paid` flag); verified live including partial-mine refund, overflow drop, and Destruction restore. |

## 3. Creative Tabs (2)

| # | Tab | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 3.1 | `minecraft:tools_and_utilities` | All 4 wands in vanilla Tools & Utilities tab | `done` | Placed via `MITD` `add_item_tab_placement` anchored after `minecraft:netherite_hoe` (`stone -> iron -> diamond -> infinity`). |
| 3.2 | `minecraft:ingredients` | Both wand cores in vanilla Ingredients tab | `done` | Placed via `MITD` `add_item_tab_placement` anchored after `minecraft:nether_star` (`core_angel -> core_destruction`). |

## 4. Recipes (7)

| # | Recipe ID | Type | Status | Notes |
|---|---|---|---|---|
| 4.1 | `constructionwand:stone_wand` | `crafting_shaped` (`#minecraft:stone_tool_materials`, `#c:rods/wooden`) | `done` | Horizontal `["##X"]` pattern to avoid MC `26.4.1` `minecraft:stone_spear` collision; verified live in crafting table. |
| 4.2 | `constructionwand:iron_wand` | `crafting_shaped` (`#c:ingots/iron`, `#c:rods/wooden`) | `done` | Horizontal `["##X"]` pattern to avoid MC `26.4.1` `minecraft:iron_spear` collision. |
| 4.3 | `constructionwand:diamond_wand` | `crafting_shaped` (`#c:gems/diamond`, `#c:rods/wooden`) | `done` | Horizontal `["##X"]` pattern to avoid MC `26.4.1` `minecraft:diamond_spear` collision. |
| 4.4 | `constructionwand:infinity_wand` | `crafting_shaped` (`#c:nether_stars`, `#c:rods/wooden`) | `done` | Horizontal `["##X"]` pattern matching the other three wand tiers. |
| 4.5 | `constructionwand:core_angel` | `crafting_shaped` (`#c:feathers`, `#c:ingots/gold`, `#c:glass_panes`) | `done` | Migrated to `26.4.1` `data/constructionwand/recipe/`. |
| 4.6 | `constructionwand:core_destruction` | `crafting_shaped` (`#c:storage_blocks/diamond`, `minecraft:diamond_pickaxe`, `#c:glass_panes`) | `done` | Migrated to `26.4.1` `data/constructionwand/recipe/`. |
| 4.7 | `constructionwand:dynamic/wand_upgrade` | Special `marrow:custom_crafting` (`RecipeWandUpgrade`) | `done` | Wired via `data/constructionwand/recipe/dynamic/wand_upgrade.json` and `.CraftEval` (`on_craft_eval` -> `eval_wand_upgrade_live`). Rejects `stone_wand` and duplicate cores; preserves damage, enchantments, custom name, and options. |

## 5. Data, Tags, Advancements, and Stats (8)

| # | ID | Kind | Status | Notes |
|---|---|---|---|---|
| 5.1 | `recipes/tools/{stone,iron,diamond,infinity}_wand` (4) | Recipe-unlock advancements | `done` | Migrated to `26.4.1` (`items`, `recipes` plural); verified unlocked live. |
| 5.2 | `recipes/misc/{core_angel,core_destruction}` (2) | Recipe-unlock advancements | `done` | Migrated to `26.4.1`; verified unlocked live. |
| 5.3 | `minecraft:enchantable/durability` (1) | Item tag (`replace: false`) | `done` | Adds `stone_wand`, `iron_wand`, `diamond_wand`. |
| 5.4 | `constructionwand:use_wand` (1) | Custom statistic (`Stats.CUSTOM`) | `done` | Registered via `MCST` and incremented via `WorldWrite.player_award_stat`; verified persisted in `players/stats/<uuid>.json`. |

## 6. Entities, Effects, Fluids, and Particles (0)

Upstream registers none.

## 7. GUIs, HUDs, and Tooltips (5)

| # | Surface | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 7.1 | `ScreenWand` layout & buttons | 2x3 grid (`160x20`, spacing `50x30`), centered wand name, `cores` disabled when 1 core, `lock`, `direction`, `replace`, `match`, `random`, hover `.desc` tooltip | `done` | Built with `kit_vanilla` (`VanillaTheme.dark()`), integer pixel-snapped, `Ui.r#region` exclusion rect, verified at `1280x720` and `3440x1440`. |
| 7.2 | `ScreenWand` close & input capture | Closes on `Escape` or `keyInventory` (`ACTION_INVENTORY`), backdrop blocks world clicks, mouse ungrabbed, cleared on load/shutdown | `done` | Uses `Ui.open_local_screen` / `close_local_screen`. |
| 7.3 | Wand item tooltip (default + Shift) | Default: `Max. %d blocks`, active core, `Press [SHIFT]`. Shift: 5 options + `Wand cores:` list | `done` | Wired to `.ItemTooltip` (`on_item_tooltip`), replacing both `%d` and `%s` (for MC `26.4.1` `Language.loadFromJson`). |
| 7.4 | Core item tooltip | Core `.desc` (gray) + `tooltip.core_tip` (aqua) | `done` | Wired to `.ItemTooltip` (`on_item_tooltip`); verified live. |
| 7.5 | Option change actionbar message | `<key><value> - <desc>` on vanilla overlay/actionbar | `done` | Sent with `WorldWrite.send_player_message` using `MSG_KIND_ACTIONBAR \| MSG_FLAG_JSON` and translatable JSON components. |

## 8. Keybinds and Shortcuts (4)

| # | Shortcut | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 8.1 | `OPTKEY` state sync | Default GLFW `341` (Left Ctrl), sends `PacketQueryUndo(bool)` on edge while holding wand | `done` | Registered in `TBL_KEYBIND` (`constructionwand:opt_key`, category `key.category.constructionwand.main`) and read via `Input.keybind_down`. |
| 8.2 | `modeKeyCombDown` + Scroll | `Sneak && (OPTKEY \|\| !ShiftOpt)` + scroll cycles `lock` (`scroll < 0` forward), cancels hotbar scroll | `done` | Calls `Core.cancel_event()` in `on_input` on scroll delta change; verified live with actionbar. |
| 8.3 | `modeKeyCombDown` + Left-click air | Cycles installed `cores` with `notify = true` | `done` | Triggered on rising LMB when `target_kind == TARGET_NONE` and no screen open; verified live. |
| 8.4 | `guiKeyCombDown` + Right-click air | `Sneak && (OPTKEY \|\| !ShiftOptGUI)` + RMB in air opens `ScreenWand` | `done` | Opens local screen via `Ui.open_local_screen` and cancels click; verified live. |

## 9. Commands (0)

Upstream registers zero commands.

## 10. Config (29 keys: 26 server + 3 client)

| # | Key(s) | Default / Range | Side | Status |
|---|---|---|---|---|
| 10.1 | `stone_wand.{limit,angel,destruction,upgradeable}` (4) | `9, 0, 0, false` | Server | `done` |
| 10.2 | `iron_wand.{limit,angel,destruction,upgradeable}` (4) | `27, 2, 9, true` | Server | `done` |
| 10.3 | `diamond_wand.{limit,angel,destruction,upgradeable}` (4) | `128, 8, 25, true` | Server | `done` |
| 10.4 | `infinity_wand.{limit,angel,destruction,upgradeable}` (4) | `1024, 16, 81, true` | Server | `done` |
| 10.5 | `{stone,iron,diamond}_wand.durability` (3) | `131, 250, 1561` (`1..i32::MAX`) | Server | `done` (non-default values sync `minecraft:max_damage` via `KEY_MAX_DAMAGE` and deduct via `damage_player_item`) |
| 10.6 | `misc.InfinityWandCreative` | `2048` (`1..i32::MAX`) | Server | `done` |
| 10.7 | `misc.MaxRange` | `100` (`0..i32::MAX`, `0` = unlimited) | Server | `done` |
| 10.8 | `misc.UndoHistory` | `3` (`0..i32::MAX`) | Server | `done` |
| 10.9 | `misc.AngelFalling` | `false` | Server | `done` (checked against `WorldRead.player_fall_distance`) |
| 10.10 | `misc.SimilarBlocks` | dirt/grass_block/coarse_dirt/podzol/mycelium/farmland/dirt_path/rooted_dirt | Server | `done` |
| 10.11 | `tileentity.TEList`, `tileentity.TEWhitelist` (2) | `["chiselsandbits"]`, `false` | Server | `done` |
| 10.12 | `keys.OptKey`, `keys.ShiftOpt`, `keys.ShiftOptGUI` (3) | `341` (`0..350`), `false`, `true` | Client | `done` |

## 11. Networking (3 packets on `constructionwand:main`, protocol v1)

| # | Packet | Dir | Status | Notes |
|---|---|---|---|---|
| 11.1 | `PacketUndoBlocks` (`0`) | S2C | `done` | Bounded (`<= 4096` positions), exact length check. |
| 11.2 | `PacketQueryUndo` (`1`) | C2S | `done` | Exact 3 bytes, `bool` `0\|1`, alive/rate-limited. |
| 11.3 | `PacketWandOption` (`2`) | C2S | `done` | Validated (UTF-8, `<= 100` B, alive, holding wand, installed-core-only, rate-limited) with `notify` translatable JSON actionbar. |

## 12. Visuals and Rendering (4)

| # | Asset / Feature | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 12.1 | Item textures (7) & models (10) | 4 wands, 2 cores, `overlay_core`, `handheld` + `generated` | `done` | Verbatim MIT PNGs (plus 128x128 nearest-neighbor `assets/constructionwand/icon.png` from `diamond_wand.png`); models migrated to `26.4.1` without deprecated `overrides`. |
| 12.2 | `26.4.1` `items/*.json` (6) + core tint | `using_core` overlay with `0xE9B115` (Angel) / `0xFF0000` (Destruction) on `layer1` | `done` | `minecraft:select` on `minecraft:custom_model_data` + `minecraft:constant` tint; verified live in slot, player doll, and first-person hand. |
| 12.3 | 3D wireframe preview (`RenderBlockPreview`) | Place/destroy/undo `VoxelShape` wireframes, cached when `count >= 2`, cancels vanilla block outline | `done` | `Gpu.line_draw` with `VoxelShape` boxes, zero-alloc cached frame emit (`@budget(max_heap_allocs: 0)`), `BEAM_NO_DEPTH` for Angel behind-block, red Destruction preview, green Undo preview, `Gpu.set_block_outline_hidden`, and zero leak on `PauseScreen`/`ChatScreen`. |
| 12.4 | Dual-resolution layout | `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) | `done` | `BEAM_PIXEL_WIDTH` wireframes and pixel-snapped centered `ScreenWand`, both verified live. |

## 13. Audio (2 triggers, 0 custom `.ogg` files)

| # | Trigger | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 13.1 | Wand place/destroy | First snapshot's `BlockSoundSet` sound, `SoundSource.BLOCKS`, `volume`, `pitch` | `done` | Uses `WorldRead.block_sounds` (`place_hash` for placement, `break_hash` with `place_hash` fallback for Destruction Core); verified via silent OpenAL Soft wave capture (`-33.7 dB` mean, `-6.2 dB` max). |
| 13.2 | Undo | `minecraft:item.chorus_fruit.teleport`, `SoundSource.PLAYERS`, `1.0`, `1.0` | `done` | Emits `WorldWrite.play_sound` with `SOUND_SRC_PLAYERS`. |

## 14. Localization (9 files)

| # | Files | Status | Notes |
|---|---|---|---|
| 14.1 | `de_de`, `en_us`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `sv_se`, `tr_tr`, `zh_cn` | `done` | All 59 upstream keys preserved in all 9 files plus 4 Marrow tab/keybind/category keys (63 keys each, 567 total). |

## 15. Cross-Mod and Container Interop (5)

| # | Integration | Status | Notes |
|---|---|---|---|
| 15.1 | `HandlerShulkerbox` (`minecraft:container`) | `done` | All 17 shulker box variants via `WorldRead.item_container_info`/`item_container_slots` (refuses `CONTAINER_INFO_HAS_LOOT_TABLE`) and atomic `WorldWrite.player_slot_container_extract`; preserves custom name and sibling contents. |
| 15.2 | `HandlerBundle` (`minecraft:bundle_contents`) | `done` | All 17 bundle variants via `item_container_*` and atomic `player_slot_container_extract`; verified live alongside shulker box extraction. |
| 15.3 | `HandlerCapability` (Forge `IItemHandler`) | `n/a` | Forge-only capability API; standalone Marrow has no Forge layer. |
| 15.4 | `HandlerBotania` (Botania `BlockProvider`) | `n/a` | Optional third-party mod not present on Marrow. |
| 15.5 | `ConstructionWandJeiPlugin` (JEI ingredient info) | `n/a` | Description lang keys preserved in all 9 locales; no Forge JEI API on Marrow (revisit if `MarrowMC/jei` adds a cross-mod info-page contract). |

## 16. Security and Conservation Invariants (6)

| # | Invariant | Status | Notes |
|---|---|---|---|
| 16.1 | Exact 1:1 Survival block consumption, 0 in Creative, atomic rollback | `done` | Verified in `wand.blood`, 80-step randomized conservation test, and live E2E. |
| 16.2 | Anti-dupe Undo (mined/replaced/double-slab/Creative->Survival) | `done` | Exact block-hash check, single-to-double slab guard, and `paid` flag blocking Creative-to-Survival refund dupes. |
| 16.3 | Atomic Survival durability deduction & clean mid-batch break | `done` | Capped to remaining durability and deducted per block with `WorldWrite.damage_player_item` (honors Unbreaking III and stops cleanly on break). |
| 16.4 | Metadata preservation on wand & never consuming tagged/named blocks | `done` | Only plain `meta_id == 0` blocks are consumed; wand sibling components survive upgrades, option edits, anvil repair, and world reload. |
| 16.5 | Server-authoritative placement, `NetC2s` validation, `mayInteract` | `done` | Server recomputes all blocks, validates every `NetC2s`, and enforces `WorldRead.player_may_interact` (spawn protection, game mode, and world border verified live). |
| 16.6 | Never suffocate living entities; never destroy bedrock/containers | `done` | Uses `block_boxes`, `entity_query_box` with `ENTITY_FLAG_LIVING`/`ENTITY_FLAG_DEAD`/`ENTITY_FLAG_SPECTATOR`, and `player_vitals`; verified live with a cow, chest, and bedrock. |

## Verification Summary (`v0.0.1`)

- `marrow check . --strict-wiring`: passed (0 violations).
- `marrow test .`: 19/19 passed (including `@budget(max_heap_allocs: 0)` wireframe test and 80-step randomized conservation test).
- `tests/e2e/01_crafting_cores_reload.json` (`1280x720`, `guiScale: 2`, save/quit/relaunch): 369/369 passed.
- `tests/e2e/02_building_modes_audio.json` (`1280x720`, `guiScale: 2`, silent `--audio-wav`): 395/395 passed (`mean_volume: -33.7 dB`, `max_volume: -6.2 dB`).
- `tests/e2e/03_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`): 83/83 passed.
- Gameplay demo capture (`1280x720`, `guiScale: 2`, silent `--audio-wav`): 642/642 passed (`constructionwand-demo.webm`, VP9 + Opus, 34.1 s, `mean_volume: -39.0 dB`, `max_volume: -6.3 dB`).
