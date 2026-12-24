# Construction Wand (Unofficial Marrow Port)

An **unofficial** standalone [Marrow](https://marrowmc.com) port of [Theta-Dev/ConstructionWand](https://github.com/Theta-Dev/ConstructionWand) (`1.21` branch, version `2.12`, commit `15089d96dd04c26b9110b44388a6133598d744d7`), written from scratch in Blood for unmodified vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with ThetaDev.

## Status

Work in progress (unreleased). All supported gameplay, rendering, networking, UI, asset, recipe, and conservation logic is implemented and unit-tested. Release `v0.0.1` is held until the remaining Marrow core SDK primitives listed in [PARITY.md](PARITY.md) land (no fragile mod-side workarounds).

## Wands and Cores

Default values match upstream `ConfigServer.java` (note that upstream's README table lists older Angel Core distances; the code uses `0 / 2 / 8 / 16`):

| Wand | Durability | Max Blocks | Upgradeable | Angel Distance | Destruction Limit |
|---|---|---|---|---|---|
| Stone Wand | 131 | 9 | No | 0 | 0 |
| Iron Wand | 250 | 27 | Yes | 2 | 9 |
| Diamond Wand | 1561 | 128 | Yes | 8 | 25 |
| Infinity Wand | Unbreakable (fireproof) | 1024 (2048 Creative) | Yes | 16 | 81 |

- **Construction Core (default):** 8-neighbor BFS extension on the clicked face, respecting `Restriction`, `Direction`, `Replacement`, `Matching`, `Random`, and offhand block override.
- **Angel Core (`core_angel`):** Places behind the targeted block (up to tier distance) or 2 blocks ahead in mid-air when right-clicking empty space (with offhand block or Random mode).
- **Destruction Core (`core_destruction`):** Removes exposed matching blocks on the clicked face (voiding them, never breaking unbreakable blocks or block entities). Restorable with Undo.

## Controls

Defaults match upstream `ConfigClient.java` (`OptKey = 341` / Left Ctrl, `ShiftOpt = false`, `ShiftOptGUI = true`):

- **Right-click block:** Run the active wand core.
- **Right-click air (not sneaking):** Place a mid-air block with Angel Core.
- **Sneak (+ OPTKEY if `ShiftOpt`) + Scroll:** Cycle placement `Restriction` lock (cancels hotbar scroll).
- **Sneak (+ OPTKEY if `ShiftOpt`) + Left-click air:** Cycle installed wand cores.
- **Sneak + OPTKEY (or Sneak if `ShiftOptGUI = false`) + Right-click air:** Open the Wand Options screen (`Escape` or inventory key closes).
- **Sneak + OPTKEY while targeting a block:** Preview the last undoable operation in green; right-click within 3 blocks to undo.

## License

MIT License. See [LICENSE](LICENSE), [LICENSE-UPSTREAM](LICENSE-UPSTREAM), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
