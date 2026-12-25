# Controlling (Unofficial Marrow Port)

![Controlling Key Binds screen](docs/cover.webp)

An **unofficial Marrow port** of [jaredlll08/Controlling](https://github.com/jaredlll08/Controlling)
(`26.4`, `MIT`), including the [jaredlll08/Searchables](https://github.com/jaredlll08/Searchables)
(`1.0`, `MIT`) query language and autocomplete engine, written in clean-room
Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with Jaredlll08,
BlameJared, upstream contributors, or Mojang Studios.

## Requirements

- **Minecraft:** Java Edition `26.4.1` (standalone vanilla, no other mod loader)
- **Marrow:** `v0.3.8+` (post-`v0.3.7` `main` `a7483680+`, `SDK_SCHEMA_HASH = 0x6406B20C1156427D`, requires `#496` and `#608`)
- **Side:** Client-only (`caps: [.Input, .InputWrite, .Hud, .Assets]`)

## Features

- **Seamless `Key Binds` replacement:** Opens automatically from
  `Options... -> Controls... -> Key Binds...` on both the title screen (before a
  world loads) and the in-game pause menu, over Minecraft's blurred background,
  and returns cleanly to `Controls` on `Done` or `Escape`. Also opens from
  `/controlling` or Mod Menu (`has_config_screen: true`).
- **Searchables syntax, highlighting, and autocomplete:** Search by binding
  name, `category:`, or `key:` with inline syntax colors (`#669BBC` keys,
  `#EECC77` terms, red underlined invalid keys), quoted terms (`"`, `'`,
  `` ` ``), mid-string caret-aware autocomplete (up to 7 visible rows with
  keyboard, wheel, and click support), `Ctrl+F` focus, right-click or `x`
  quick-clear, and two-step `Escape`.
- **Filters, sorting, and free keys:** Filter by `Show Unbound` or
  `Show Conflicts`, cycle all 5 sort orders (`None`, `A->Z`, `Z->A`,
  `Key A->Z`, `Key Z->A`), or click `Toggle Free` to browse and search every
  unbound keyboard and mouse key from `InputConstants.Key.NAME_MAP`.
- **Full rebinding for vanilla and Marrow mods:** Rebind vanilla `KeyMapping`s
  and Marrow `TBL_KEYBIND` entries to any SDL3 keyboard key, mouse button
  (including Mouse 4 and Mouse 5+), or modifier chord (such as `SHIFT + K` on
  modifier-capable mod bindings). Press `Escape` while capturing to unbind
  without closing the screen. Changes apply immediately via
  `KeyMapping.resetMapping()` and persist via `Options.save()`.
- **Conflict detection and safe resets:** Conflicting bindings display a `3px`
  marker bar, yellow/gold `[ key ]` brackets, and a hover tooltip listing the
  category and every conflicting binding. Unmodified vanilla-vs-vanilla defaults
  (such as `F3+<key>` debug shortcuts) are ignored just like vanilla `26.4.1`,
  while all rebound keys and mod keybind conflicts are flagged. Includes
  per-row `Reset` and two-click `Reset Keys` -> `Confirm?`.
- **Translations:** 28 merged locale files under `assets/controlling/lang/`
  (287 entries: all 25 Controlling locales plus `options.search` from all 27
  Searchables locales), honoring the active Minecraft language.

## Search Syntax

- `jump` - Case-insensitive match on binding name (default component).
- `name:jump` - Explicit binding name filter (or `key.keyboard.*` in Free Keys).
- `category:movement` - Filter by localized category label.
- `key:space` - Filter by localized bound key label (excludes unbound bindings).
- `key:"left button"` - Quote terms containing spaces or quotes using `"`, `'`,
  or `` ` ``.
- `category:movement jump` - Combine multiple terms in any order (logical AND).

## Client Commands

All subcommands run locally on the client and are never sent to the server:

- `/controlling` (or `/controlling open`, `/controlling keys`) - Open the Key Binds screen.
- `/controlling reload` - Reload cached localization labels and resync the keybind catalog.
- `/controlling status` - Print local sync status, revision, binding count, and known-key count.
- `/controlling help` - Print command usage.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile --release . -o controlling.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License and Attribution

Licensed under `MIT` (see `LICENSE`). Verbatim upstream licenses are preserved
in `LICENSE-UPSTREAM` (Controlling) and `LICENSE-SEARCHABLES` (Searchables).
Full provenance, pinned commit SHAs, and asset audit notes are in
`THIRD_PARTY_NOTICES.md`.
