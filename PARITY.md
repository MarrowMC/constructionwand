# Construction Wand Parity Manifest

- **Upstream:** `https://github.com/Theta-Dev/ConstructionWand`
- **Branch / Version:** `1.21` (`2.12`)
- **Pinned commit SHA:** `15089d96dd04c26b9110b44388a6133598d744d7`
- **License:** MIT (`b33b4c37f7c512597db73f83df89cdf4897562d2`)
- **Target:** Standalone Marrow on unmodified vanilla Minecraft `26.4.1` (audited against SDK snapshot `f2ab81b0`, `SDK_SCHEMA_HASH=0x04393F27529464E3`)
- **Status values:** `done`, `blocked:<GAP-ID>`, `n/a` (Forge-only optional third-party mod not on Marrow)

## Summary Counts

| Surface | Upstream Count | `done` | `blocked` | `n/a` |
|---|---:|---:|---:|---:|
| 1. Blocks | 0 | 0 | 0 | 0 |
| 2. Items & Wand Mechanics | 12 | 5 | 7 | 0 |
| 3. Creative Tabs | 2 (vanilla) | 0 | 1 | 0 |
| 4. Recipes | 7 (6 shaped + 1 special) | 6 | 1 | 0 |
| 5. Data, Tags, Advancements, Stats | 8 (6 adv + 1 tag + 1 stat) | 7 | 1 | 0 |
| 6. Entities / Effects / Fluids / Particles | 0 | 0 | 0 | 0 |
| 7. GUIs, HUDs & Tooltips | 5 | 2 | 3 | 0 |
| 8. Keybinds & Shortcuts | 4 | 4 | 0 | 0 |
| 9. Commands | 0 | 0 | 0 | 0 |
| 10. Config (Server + Client) | 29 keys | 25 | 4 | 0 |
| 11. Networking | 3 packets | 2 | 1 | 0 |
| 12. Visuals & Rendering | 4 | 3 | 1 | 0 |
| 13. Audio | 2 triggers | 0 | 2 | 0 |
| 14. Localization | 9 files (59 keys each) | 9 | 0 | 0 |
| 15. Cross-Mod & Container Interop | 5 | 0 | 2 | 3 |
| 16. Security & Conservation | 6 | 3 | 3 | 0 |

## 1. Blocks (0)

Upstream registers zero blocks and zero block entities.

## 2. Items and Wand Mechanics (6 items, 3 cores, 2 suppliers, undo)

| # | Item / Feature | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 2.1 | `constructionwand:stone_wand` | `max_stack=1`, `durability=131`, `limit=9`, `angel=0`, `destruction=0`, `upgradeable=false`, repair `#minecraft:stone_tool_materials`, `isCorrectToolForDrops=false`, anvil-enchantable (`#minecraft:enchantable/durability`) | `blocked:GAP-CW-03,GAP-CW-04` | Registered in `defs.blood` + `enchantable/durability` tag; awaits `hurtAndBreak` and `DataComponents.REPAIRABLE`. |
| 2.2 | `constructionwand:iron_wand` | `max_stack=1`, `durability=250`, `limit=27`, `angel=2`, `destruction=9`, `upgradeable=true`, repair `#minecraft:iron_tool_materials` | `blocked:GAP-CW-01,GAP-CW-03,GAP-CW-04` | Registered; awaits `hurtAndBreak`, `REPAIRABLE`, and `wand_upgrade` recipe hook. |
| 2.3 | `constructionwand:diamond_wand` | `max_stack=1`, `durability=1561`, `limit=128`, `angel=8`, `destruction=25`, `upgradeable=true`, repair `#minecraft:diamond_tool_materials` | `blocked:GAP-CW-01,GAP-CW-03,GAP-CW-04` | Registered; awaits `hurtAndBreak`, `REPAIRABLE`, and `wand_upgrade` recipe hook. |
| 2.4 | `constructionwand:infinity_wand` | `max_stack=1`, unbreakable, `fireResistant` (`ITEM_FIREPROOF`), `limit=1024` (`2048` Creative), `angel=16`, `destruction=81`, `upgradeable=true` | `done` | Registered with `ITEM_FIREPROOF` and `durability=0`; core installation tracked under `4.7`. |
| 2.5 | `constructionwand:core_angel` | `max_stack=1`, color `0xE9B115`, `ActionAngel` | `done` | Item registered; tooltip in `7.4`, install recipe in `4.7`. |
| 2.6 | `constructionwand:core_destruction` | `max_stack=1`, color `0xFF0000`, `ActionDestruction` | `done` | Item registered; tooltip in `7.4`, install recipe in `4.7`. |
| 2.7 | `WandOptions` & sibling component preservation | `cores` (ordered, `default` at 0), `lock` (`nolock`), `direction` (`target`), `replace` (`true`), `match` (`similar`), `random` (`false`) | `blocked:GAP-CW-02` | Full `MCP1` + `marrow_mcp1` + `custom_model_data` codec implemented and persisted; preserving JVM-originated sibling components (anvil enchants/rename/Mending) requires `WorldRead.component_get`. |
| 2.8 | `ActionConstruction` + `PlaceSnapshot` | 8-neighbor BFS, `lock`, `match`, `replace`, `TARGET` prop copy (`facing`, `rotation`, `axis`, `half`, `shape`, `type != double`), `PLAYER` `getStateForPlacement`, `canSurvive`, `setPlacedBy`, `BlockItem` mapping, TE blacklist/whitelist | `blocked:GAP-CW-07` | BFS, `lock`, `match`, `replace`, `TARGET` prop copy (no double-slab dupe), basic `PLAYER` orientation, TE filter, and same-ID `BlockItem` catalog are done; full `getStateForPlacement`, `canSurvive`, `setPlacedBy`, fractional hit offset, and mismatched `BlockItem` IDs require `GAP-CW-07`. |
| 2.9 | `SupplierInventory` & `SupplierRandom` + offhand override | Offhand `BlockItem` override; `Similar`/`Any` replacement supply; `RandomPool` weighted by hotbar+offhand slots; take order: main loose -> main containers -> hotbar+offhand containers -> hotbar+offhand loose | `blocked:GAP-CW-08` | Exact supplier & take order implemented; `MarrowItem.useOn` returning client `PASS` causes vanilla `OFF_HAND` fallthrough when holding a block in offhand. |
| 2.10 | `ActionAngel` | Behind-block step `1..=limit` opposite clicked face; mid-air `entityPositionVec + lookAngle * 2` (`Math.round`); reject if `!creative && !AngelFalling && fallDistance > 10` | `blocked:GAP-CW-10` | Behind-block and mid-air math implemented; `fallDistance` check takes `fall_distance: f32` and awaits `WorldRead.player_fall_distance`. |
| 2.11 | `ActionDestruction` + `DestroySnapshot` | 8-neighbor BFS on clicked face, `isBlockPermeable(pos + breakFace)`, voids blocks, no drops, restores on Undo when all targets empty/replaceable and entity-free | `done` | Protects `hardness < 0` (bedrock/unbreakable) and `BLOCK_ENTITY` (containers) from destruction and NBT loss. |
| 2.12 | `UndoHistory` | Per-player (UUID), max `UndoHistory` (default 3), cleared on logout, same-dim, `withinRange` (`dist_sq < 9`), `PlaceSnapshot` refunds to inv + drops overflow, no durability refund, `DestroySnapshot` restores all-or-nothing | `done` | Anti-dupe hardened: exact block match (plus no single-to-double slab deletion) and `paid` flag blocking Creative-to-Survival refund dupes. |

## 3. Creative Tabs

| # | Tab | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 3.1 | Vanilla tab injection | Wands in `minecraft:tools_and_utilities`, cores in `minecraft:ingredients` | `blocked:GAP-CW-12` | `Mc264Adapter` cannot yet append to existing vanilla tabs; uses dedicated `constructionwand:main` (icon `diamond_wand`, linked by `id_hash`) until `GAP-CW-12` lands. |

## 4. Recipes (7)

| # | Recipe ID | Type | Status | Notes |
|---|---|---|---|---|
| 4.1 | `constructionwand:stone_wand` | `crafting_shaped` (`#minecraft:stone_tool_materials`, `#c:rods/wooden`) | `done` | Migrated to `26.4.1` `data/constructionwand/recipe/`. |
| 4.2 | `constructionwand:iron_wand` | `crafting_shaped` (`#c:ingots/iron`, `#c:rods/wooden`) | `done` | Migrated to `26.4.1`. |
| 4.3 | `constructionwand:diamond_wand` | `crafting_shaped` (`#c:gems/diamond`, `#c:rods/wooden`) | `done` | Migrated to `26.4.1`. |
| 4.4 | `constructionwand:infinity_wand` | `crafting_shaped` (`#c:nether_stars`, `#c:rods/wooden`) | `done` | Migrated to `26.4.1`. |
| 4.5 | `constructionwand:core_angel` | `crafting_shaped` (`#c:feathers`, `#c:ingots/gold`, `#c:glass_panes`) | `done` | Migrated to `26.4.1`. |
| 4.6 | `constructionwand:core_destruction` | `crafting_shaped` (`#c:storage_blocks/diamond`, `minecraft:diamond_pickaxe`, `#c:glass_panes`) | `done` | Migrated to `26.4.1`. |
| 4.7 | `constructionwand:dynamic/wand_upgrade` | Special `CustomRecipe` (`RecipeWandUpgrade`) | `blocked:GAP-CW-01` | Pure-Blood `eval_wand_upgrade_recipe` implemented and tested; JSON omitted until `marrow:custom_crafting` / `HOOK_CRAFT_EVAL` lands so `--strict-logs` stays clean. |

## 5. Data, Tags, Advancements, and Stats (8)

| # | ID | Kind | Status | Notes |
|---|---|---|---|---|
| 5.1 | `recipes/tools/{stone,iron,diamond,infinity}_wand` (4) | Recipe-unlock advancements | `done` | Migrated to `26.4.1` (`items`, `recipes` plural). |
| 5.2 | `recipes/misc/{core_angel,core_destruction}` (2) | Recipe-unlock advancements | `done` | Migrated to `26.4.1`. |
| 5.3 | `minecraft:enchantable/durability` (1) | Item tag (`replace: false`) | `done` | Adds `stone_wand`, `iron_wand`, `diamond_wand`. |
| 5.4 | `constructionwand:use_wand` (1) | Custom statistic (`Stats.CUSTOM`) | `blocked:GAP-CW-11` | Awaits `MCNT` custom stat + `WorldWrite.award_stat`. |

## 6. Entities, Effects, Fluids, and Particles (0)

Upstream registers none.

## 7. GUIs, HUDs, and Tooltips (5)

| # | Surface | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 7.1 | `ScreenWand` layout & buttons | 2x3 grid (`160x20`, spacing `50x30`), centered wand name, `cores` disabled when 1 core, `lock`, `direction`, `replace`, `match`, `random`, hover `.desc` tooltip | `done` | Built with `kit_vanilla.mc_button_sdk` and `mc_tooltip_sdk`, integer pixel-snapped, `Ui.r#region` exclusion rect, session-only. |
| 7.2 | `ScreenWand` close & input capture | Closes on `Escape` or `keyInventory` (`ACTION_INVENTORY`), backdrop blocks world clicks, mouse ungrabbed, cleared on load/shutdown | `done` | Uses `Ui.open_local_screen` / `close_local_screen`. |
| 7.3 | Wand item tooltip (default + Shift) | Default: `Max. %d blocks`, active core, `Press [SHIFT]`. Shift: 5 options + `Wand cores:` list | `blocked:GAP-CW-05` | `build_wand_tooltip_lines` implemented and tested; awaits `HOOK_ITEM_TOOLTIP`. |
| 7.4 | Core item tooltip | Core `.desc` (gray) + `tooltip.core_tip` (aqua) | `blocked:GAP-CW-05` | `build_core_tooltip_lines` implemented and tested; awaits `HOOK_ITEM_TOOLTIP`. |
| 7.5 | Option change actionbar message | `<key><value> - <desc>` on vanilla overlay/actionbar | `blocked:GAP-CW-09` | `format_option_message` implemented and tested; awaits `WorldWrite.send_player_message`. |

## 8. Keybinds and Shortcuts (4)

| # | Shortcut | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 8.1 | `OPTKEY` state sync | Default GLFW `341` (Left Ctrl), sends `PacketQueryUndo(bool)` on edge while holding wand | `done` | Also declared in `TBL_KEYBIND` (`constructionwand:opt_key`) for future Controls-screen wiring (`GAP-CW-12`). |
| 8.2 | `modeKeyCombDown` + Scroll | `Sneak && (OPTKEY \|\| !ShiftOpt)` + scroll cycles `lock` (`scroll < 0` forward), cancels hotbar scroll | `done` | Calls `Core.cancel_event()` in `on_input` on scroll delta change. |
| 8.3 | `modeKeyCombDown` + Left-click air | Cycles installed `cores` with `notify = true` | `done` | Triggered on rising LMB when `target_kind == TARGET_NONE` and no screen open. |
| 8.4 | `guiKeyCombDown` + Right-click air | `Sneak && (OPTKEY \|\| !ShiftOptGUI)` + RMB in air opens `ScreenWand` | `done` | Opens local screen via `Ui.open_local_screen` and cancels click. |

## 9. Commands (0)

Upstream registers zero commands.

## 10. Config (29 keys: 26 server + 3 client)

| # | Key(s) | Default / Range | Side | Status |
|---|---|---|---|---|
| 10.1 | `stone_wand.{limit,angel,destruction,upgradeable}` (4) | `9, 0, 0, false` | Server | `done` |
| 10.2 | `iron_wand.{limit,angel,destruction,upgradeable}` (4) | `27, 2, 9, true` | Server | `done` |
| 10.3 | `diamond_wand.{limit,angel,destruction,upgradeable}` (4) | `128, 8, 25, true` | Server | `done` |
| 10.4 | `infinity_wand.{limit,angel,destruction,upgradeable}` (4) | `1024, 16, 81, true` | Server | `done` |
| 10.5 | `{stone,iron,diamond}_wand.durability` (3) | `131, 250, 1561` (`1..i32::MAX`) | Server | `blocked:GAP-CW-02,GAP-CW-03` (parsed & used for limit checks; live `MAX_DAMAGE` override/damage awaits core) |
| 10.6 | `misc.InfinityWandCreative` | `2048` (`1..i32::MAX`) | Server | `done` |
| 10.7 | `misc.MaxRange` | `100` (`0..i32::MAX`, `0` = unlimited) | Server | `done` |
| 10.8 | `misc.UndoHistory` | `3` (`0..i32::MAX`) | Server | `done` |
| 10.9 | `misc.AngelFalling` | `false` | Server | `blocked:GAP-CW-10` (parsed; live `fallDistance` awaits core) |
| 10.10 | `misc.SimilarBlocks` | dirt/grass_block/coarse_dirt/podzol/mycelium/farmland/dirt_path/rooted_dirt | Server | `done` |
| 10.11 | `tileentity.TEList`, `tileentity.TEWhitelist` (2) | `["chiselsandbits"]`, `false` | Server | `done` |
| 10.12 | `keys.OptKey`, `keys.ShiftOpt`, `keys.ShiftOptGUI` (3) | `341` (`0..350`), `false`, `true` | Client | `done` |

## 11. Networking (3 packets on `constructionwand:main`, protocol v1)

| # | Packet | Dir | Status | Notes |
|---|---|---|---|---|
| 11.1 | `PacketUndoBlocks` (`0`) | S2C | `done` | Bounded (`<= 4096` positions), exact length check. |
| 11.2 | `PacketQueryUndo` (`1`) | C2S | `done` | Exact 3 bytes, `bool` `0\|1`, alive/rate-limited. |
| 11.3 | `PacketWandOption` (`2`) | C2S | `blocked:GAP-CW-09` | Validated (UTF-8, `<= 100` B, alive, holding wand, installed-core-only, rate-limited); `notify` actionbar awaits `GAP-CW-09`. |

## 12. Visuals and Rendering (4)

| # | Asset / Feature | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 12.1 | Item textures (7) & models (10) | 4 wands, 2 cores, `overlay_core`, `handheld` + `generated` | `done` | Verbatim MIT PNGs; models migrated to `26.4.1` without deprecated `overrides`. |
| 12.2 | `26.4.1` `items/*.json` (6) + core tint | `using_core` overlay with `0xE9B115` (Angel) / `0xFF0000` (Destruction) on `layer1` | `done` | `minecraft:select` on `minecraft:custom_model_data` + `minecraft:constant` tint. |
| 12.3 | 3D wireframe preview (`RenderBlockPreview`) | Place/destroy `(0,0,0,0.4)`, undo `(0,1,0,0.4)`, cached when `count >= 2`, cancels vanilla block outline | `blocked:GAP-CW-12` | `Gpu.line_draw` preview with `VoxelShape` boxes, Z-fight offset, and zero-alloc cached frame emit is done; suppressing vanilla's single-block outline awaits `GAP-CW-12`. |
| 12.4 | Dual-resolution layout | `1280x720` (`guiScale: 2`) and `3440x1440` (`guiScale: 3`) | `done` | `BEAM_PIXEL_WIDTH` wireframes + pixel-snapped centered `ScreenWand`. |

## 13. Audio (2 triggers, 0 custom `.ogg` files)

| # | Trigger | Upstream Spec | Status | Notes |
|---|---|---|---|---|
| 13.1 | Wand place/destroy | First snapshot's `BlockSoundSet.placeSound()`, `SoundSource.BLOCKS`, `volume`, `pitch` | `blocked:GAP-CW-06` | Awaits `WorldRead.block_sounds` and server-side `play_sound`. |
| 13.2 | Undo | `minecraft:item.chorus_fruit.teleport`, `SoundSource.PLAYERS`, `1.0`, `1.0` | `blocked:GAP-CW-06` | Emits `WorldWrite.play_sound` (works on integrated client); dedicated-server broadcast + `SoundSource.PLAYERS` awaits `GAP-CW-06`. |

## 14. Localization (9 files)

| # | Files | Status | Notes |
|---|---|---|---|
| 14.1 | `de_de`, `en_us`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `sv_se`, `tr_tr`, `zh_cn` | `done` | All 59 upstream keys preserved in all 9 files + 3 Marrow tab/keybind keys (62 keys each). |

## 15. Cross-Mod and Container Interop (5)

| # | Integration | Status | Notes |
|---|---|---|---|
| 15.1 | `HandlerShulkerbox` (`minecraft:container`) | `blocked:GAP-CW-02` | Pure-Blood `MCP1`/NBT handler implemented & tested; awaits `WorldRead.component_get`. |
| 15.2 | `HandlerBundle` (`minecraft:bundle_contents`) | `blocked:GAP-CW-02` | Pure-Blood `MCP1`/NBT handler implemented & tested; awaits `WorldRead.component_get`. |
| 15.3 | `HandlerCapability` (Forge `IItemHandler`) | `n/a` | Forge-only capability API; standalone Marrow has no Forge layer. |
| 15.4 | `HandlerBotania` (Botania `BlockProvider`) | `n/a` | Optional third-party mod not present on Marrow. |
| 15.5 | `ConstructionWandJeiPlugin` (JEI ingredient info) | `n/a` | Description lang keys preserved in all 9 locales; no Forge JEI API on Marrow (revisit if `MarrowMC/jei` adds a cross-mod info-page contract). |

## 16. Security and Conservation Invariants (6)

| # | Invariant | Status | Notes |
|---|---|---|---|
| 16.1 | Exact 1:1 Survival block consumption, 0 in Creative, atomic rollback | `done` | Verified in `wand.blood` and randomized conservation tests. |
| 16.2 | Anti-dupe Undo (mined/replaced/double-slab/Creative->Survival) | `done` | Tightened over upstream `ReplacementRegistry.matchBlocks` to prevent `grass_block`/`podzol` -> `dirt` swap upgrades and Creative->Survival refund dupes. |
| 16.3 | Atomic Survival durability deduction & clean mid-batch break | `blocked:GAP-CW-03` | Capped to `remaining_durability`; live `hurtAndBreak` awaits `GAP-CW-03`. |
| 16.4 | Metadata preservation on wand & never consuming tagged/named blocks | `blocked:GAP-CW-02` | Only plain `meta_id == 0` blocks are consumed; JVM-originated wand sibling components await `GAP-CW-02`. |
| 16.5 | Server-authoritative placement, `NetC2s` validation, `mayInteract` | `blocked:GAP-CW-07` | Server recomputes all blocks (never trusts client block lists) and validates every `NetC2s`; spawn protection & world border await `player_may_interact`. |
| 16.6 | Never suffocate living entities; never destroy bedrock/containers | `done` | Uses `block_boxes` + `entity_query_box` + `player_vitals` (spectator-filtered); `ENTITY_FLAG_LIVING`/`SPECTATOR` enhancement tracked in `GAP-CW-10`. |
