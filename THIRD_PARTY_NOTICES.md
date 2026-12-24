# Third-Party Notices

This repository is an **unofficial Marrow port** of Construction Wand, written
from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made
by, endorsed by, or affiliated with ThetaDev or the upstream Construction Wand
contributors.

## Upstream: Construction Wand

- **Repository:** https://github.com/Theta-Dev/ConstructionWand
- **Author:** ThetaDev (and upstream localization contributors)
- **Branch:** `1.21` (upstream version `2.12`)
- **Pinned commit SHA:** `15089d96dd04c26b9110b44388a6133598d744d7`
- **License:** MIT License (`Copyright (c) 2021 ThetaDev`), preserved verbatim in `LICENSE-UPSTREAM`
- **License blob SHA-1:** `b33b4c37f7c512597db73f83df89cdf4897562d2`

### License Audit Summary

- Root `LICENSE` and `src/main/resources/META-INF/mods.toml` both declare `MIT License` (`ThetaDev`).
- Full recursive tree scan found zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `LICENSE.ASSETS` files.
- Zero sound files, zero bundled fonts, and zero vanilla-derived `textures/gui/*.png` sheets exist in upstream.
- All 7 item textures under `assets/constructionwand/textures/item/` (`stone_wand.png`, `iron_wand.png`, `diamond_wand.png`, `infinity_wand.png`, `core_angel.png`, `core_destruction.png`, `overlay_core.png`) are original MIT-licensed assets (matching `.xcf` source files exist in upstream `images/textures/`).
- All 9 localization files under `assets/constructionwand/lang/` (`de_de`, `en_us`, `ja_jp`, `ko_kr`, `pt_br`, `ru_ru`, `sv_se`, `tr_tr`, `zh_cn`) are imported under MIT with `itemGroup.constructionwand.main`, `key.categories.constructionwand`, and `key.constructionwand.opt_key` added.

### Exclusions

- Upstream Java source, Gradle wrapper/scripts, `images/` promotional renders and `.xcf` sources, `notes/`, and `META-INF/mods.toml` are not copied. All Blood code is clean-room.
- Forge-only optional integrations (`HandlerBotania`, `HandlerCapability`, and Forge `IModPlugin` wiring) are excluded per Marrow's standalone design.
