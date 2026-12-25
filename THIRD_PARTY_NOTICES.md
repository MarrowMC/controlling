# Third-Party Notices

This repository is an **unofficial Marrow port** of **Controlling** (including
its **Searchables** query syntax and autocomplete behavior), written in
clean-room Blood for standalone vanilla Minecraft `26.4.1`. It is not made by,
endorsed by, or affiliated with Jaredlll08, BlameJared, upstream contributors,
or Mojang Studios.

## Upstream Projects

### Controlling

- **Repository:** https://github.com/jaredlll08/Controlling
- **Branch:** `26.4.1`
- **Upstream version:** `26.4` (targeting Minecraft `26.4.1`)
- **Pinned commit SHA:** `037aa4e93654a02b9416547fe402fa3a401d8a8f` (2026-12-19)
- **License:** `MIT` (verbatim copy in `LICENSE-UPSTREAM`)
- **License blob SHA:** `6432d5b41176c00f4971a2b0a1e27034c7731eb4`
- **Copyright:** `Copyright (c) 2021 Jared`
- **Author:** Jaredlll08

### Searchables (query syntax, autocomplete, and `options.search` translations)

- **Repository:** https://github.com/jaredlll08/Searchables
- **Branch:** `26.4.1`
- **Upstream version:** `1.0` (targeting Minecraft `26.4.1`)
- **Pinned commit SHA:** `f572d3f03adee120260d8abf3735ba91705f5837` (2026-12-19)
- **License:** `MIT` (verbatim copy in `LICENSE-SEARCHABLES`)
- **License blob SHA:** `a3908b933ad2f12fdd9fed83f4bb6de646dd6c08`
- **Copyright:** `Copyright (c) 2023 Jared`
- **Author:** Jaredlll08

## License and Asset Audit

A full recursive scan of both pinned upstream trees found:

- **Controlling:** One root `LICENSE` (`MIT`), matching `MIT` declarations in
  `fabric/src/main/resources/fabric.mod.json` and
  `neoforge/src/main/resources/META-INF/neoforge.mods.toml`. Zero nested
  `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*` files. Zero sounds, zero
  fonts, and zero GUI texture PNGs. 25 valid JSON translation files under
  `common/src/main/resources/assets/controlling/lang/`.
- **Searchables:** One root `LICENSE` (`MIT`), matching `MIT` declarations in
  mod metadata. Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, or `CREDITS*`
  files. Zero sounds, zero fonts, and zero GUI texture PNGs. 27 valid JSON
  translation files under `common/src/main/resources/assets/searchables/lang/`.
- **Imported translations (`assets/controlling/lang/*.json`, 28 files):**
  - All 25 upstream Controlling translation files (`de_de`, `en_ca`, `en_pt`,
    `en_ud`, `en_us`, `es_ar`, `es_es`, `fi_fi`, `fr_fr`, `hi_in`, `it_it`,
    `ja_jp`, `kk_kz`, `ko_kr`, `lzh`, `nl_nl`, `pl_pl`, `pt_br`, `ru_ru`,
    `ta_in`, `tr_tr`, `uk_ua`, `zh_cn`, `zh_hk`, `zh_tw`).
  - The `options.search` key from all 27 upstream Searchables translation files
    merged into the 24 shared locales plus 3 Searchables-only locales (`cs_cz`,
    `nl_be`, `pt_pt`).
- No upstream build scripts, Gradle wrapper binaries, git hooks, or Java sources
  were executed or copied into this repository. All `.blood` source files are
  clean-room implementations.
- **Imported icon (`assets/controlling/icon.png`):** Resized to a 64x64 RGBA PNG
  from upstream `Controlling/common/src/main/resources/icon.png` (MIT,
  `Copyright (c) 2021 Jared`, blob SHA
  `e075d8c21d35a2d442f50d0fd9cc0f1538237abf`, 400x400 grayscale, 12,416 bytes;
  visually inspected monochrome key silhouette, not Mojang-derived) for Mod Menu
  and `MCAT` display.

## Exclusions

- `Searchables/common/src/main/resources/icon.png` (blob SHA
  `12ea5a9caa0de4f55a95bf4dd58e14b37a4b73ad`): omitted (unused at runtime).
- `Searchables` `modmenu.descriptionTranslation.searchables` entries: omitted
  (this port embeds Searchables behavior directly inside `controlling`).
- `gradle/wrapper/gradle-wrapper.jar`, `gradlew`, `gradlew.bat`, `build-logic/`,
  and all Fabric/NeoForge/Mixin/AccessWidener/AccessTransformer files: excluded
  (Marrow is standalone and compiles Blood directly).
- Zero Mojang-derived textures, fonts, or sounds are bundled; all UI is drawn
  with Marrow's native `kit_vanilla` 9-slice bevels.
