# Construction Wand (Unofficial Marrow Port)

![Construction Wand 5x3 wireframe preview on Minecraft 26.4.1](docs/cover.webp)

An **unofficial** standalone [Marrow](https://marrowmc.com) port of [Theta-Dev/ConstructionWand](https://github.com/Theta-Dev/ConstructionWand) (`1.21` branch, version `2.12`, commit `15089d96dd04c26b9110b44388a6133598d744d7`), written from scratch in Blood for unmodified vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with ThetaDev.

## Status

`v0.0.1` pre-release. All 93 applicable upstream features are implemented and verified (see [PARITY.md](PARITY.md); 3 Forge-only optional integrations are marked `n/a`).

- **Minecraft:** `26.4.1` (vanilla, standalone Marrow, no other mod loaders)
- **Marrow runtime:** `v0.3.8+` (built and verified against post-`v0.3.7` snapshot `47465913`, `SDK_SCHEMA_HASH=0x820F30BED43AFD52`)
- **Side:** Both (client and server)

## Wands and Cores

Default values match upstream `ConfigServer.java` (upstream's README table lists older Angel Core distances; the code uses `0 / 2 / 8 / 16`):

| Wand | Durability | Max Blocks | Upgradeable | Angel Distance | Destruction Limit | Repair Material |
|---|---|---|---|---|---|---|
| Stone Wand | 131 | 9 | No | 0 | 0 | `#minecraft:stone_tool_materials` |
| Iron Wand | 250 | 27 | Yes | 2 | 9 | `#minecraft:iron_tool_materials` |
| Diamond Wand | 1561 | 128 | Yes | 8 | 25 | `#minecraft:diamond_tool_materials` |
| Infinity Wand | Unbreakable (fireproof) | 1024 (2048 Creative) | Yes | 16 | 81 | None |

- **Construction Core (default):** 8-neighbor BFS extension on the clicked face, respecting `Restriction`, `Direction`, `Replacement`, `Matching`, `Random`, and offhand block override. Pulls blocks from your inventory, all 17 shulker box variants, and all 17 bundle variants (skipping unopened loot-table containers and named/tagged blocks).
- **Angel Core (`core_angel`):** Places behind the targeted block (up to tier distance, with an X-ray wireframe preview) or 2 blocks ahead in mid-air when right-clicking empty space with an offhand block or Random mode. Blocked in Survival when falling more than 10 blocks unless `AngelFalling` is enabled.
- **Destruction Core (`core_destruction`):** Removes exposed matching blocks on the clicked face with a red wireframe preview (voiding them, never breaking unbreakable blocks or block entities). Restorable with Undo.

## Crafting on Minecraft 26.4.1

Minecraft `26.4.1` added vanilla spears using the exact diagonal `["  X", " # ", "#  "]` recipe pattern. To keep both vanilla spears and Construction Wands craftable at the exact upstream cost, all four wands use the horizontal 3x1 pattern `["##X"]` (two `#c:rods/wooden` and one tier material) in a crafting table.

Combine an upgradeable wand (Iron, Diamond, or Infinity) with an Angel Core or Destruction Core in any crafting grid to install it. Damage, enchantments, custom names, and wand options are preserved.

In Creative mode, wands appear in **Tools & Utilities** after the Netherite Hoe, and cores appear in **Ingredients** after the Nether Star.

## Controls

Defaults match upstream `ConfigClient.java` (`OPTKEY` = Left Ctrl, rebindable in Minecraft's Controls menu; `ShiftOpt = false`, `ShiftOptGUI = true`):

- **Right-click block:** Run the active wand core.
- **Right-click air (not sneaking):** Place a mid-air block with Angel Core.
- **Sneak (+ OPTKEY if `ShiftOpt`) + Scroll:** Cycle placement `Restriction` lock (cancels hotbar scroll and prints an actionbar message).
- **Sneak (+ OPTKEY if `ShiftOpt`) + Left-click air:** Cycle installed wand cores.
- **Sneak + OPTKEY (or Sneak if `ShiftOptGUI = false`) + Right-click air:** Open the Wand Options screen (`Escape` or inventory key closes).
- **Sneak + OPTKEY while targeting a block:** Preview the last undoable operation in green; right-click within 3 blocks to undo.
- **Hold Shift over a wand:** Expand the tooltip to view all options and installed cores.

## Verification

- `marrow check . --strict-wiring`: 0 violations.
- `marrow test .`: 19/19 passed (including `@budget(max_heap_allocs: 0)` wireframe rendering and an 80-step randomized conservation test).
- Live headless Minecraft `26.4.1` E2E (`tests/e2e/`): 847/847 checks passed across `01_crafting_cores_reload.json` (369/369, with save/quit/relaunch and `constructionwand:use_wand` stat persistence), `02_building_modes_audio.json` (395/395, with silent OpenAL Soft audio capture at `-33.7 dB` mean / `-6.2 dB` max), and `03_ultrawide_1440p.json` (83/83 at `3440x1440`, `guiScale: 3`).

## License

MIT License. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
