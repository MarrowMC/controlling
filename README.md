# Controlling (Unofficial Marrow Port)

An **unofficial Marrow port** of [jaredlll08/Controlling](https://github.com/jaredlll08/Controlling)
(`26.4`, `MIT`), including the [jaredlll08/Searchables](https://github.com/jaredlll08/Searchables)
(`1.0`, `MIT`) query language and autocomplete engine, written in clean-room
Blood for standalone vanilla Minecraft `26.4.1`.

This project is not made by, endorsed by, or affiliated with Jaredlll08,
BlameJared, upstream contributors, or Mojang Studios.

## Status

**Pre-release (blocked on Marrow core SDK primitives; `v0.0.1` not yet tagged).**

- **Complete and tested:**
  - Zero-allocation Searchables scanner, parser, predicate compiler, syntax
    formatter, quoting rules, and autocomplete dropdown state (`search.blood`).
  - Keybind catalog sorting (`KeyMapping.compareTo`), `.hidden` category
    filtering, CSR conflict matrix (with SDL3 `(type, code)` separation,
    modifier-chord overlap, and `KEYCTX_*` awareness), `DisplayMode` (`All`,
    `None`, `Conflicting`), `SortOrder` (`None`, `A->Z`, `Z->A`, `Key A->Z`,
    `Key Z->A`), `FreeKeysList`, key/mouse/chord capture state machine, and
    two-click `Reset Keys` -> `Confirm?` (`model.blood`).
  - Localization loader (`i18n.blood`) and 28 merged translation files under
    `assets/controlling/lang/` (287 entries: all 25 Controlling locales plus
    `options.search` from all 27 Searchables locales).
  - Native Minecraft pixel-art `Key Binds` screen (`screen.blood`, built with
    `kit_vanilla`) and client-only `/controlling` command (`lib.blood`),
    verified live on headless Minecraft `26.4.1` at `1280x720` and `3440x1440`.
- **Awaiting Marrow core (`GAP-CTRL-01..GAP-CTRL-07`, `GAP-TOP-07`, `GAP-TOP-09` in `PARITY.md`):**
  - Enumerating and mutating `Options.keyMappings` (`KeyMapping.setKey`,
    `KeyMapping.resetMapping`, `Options.save`) and registering `TBL_KEYBIND`.
  - Enumerating `InputConstants.Key.NAME_MAP` and localized key display names.
  - Intercepting `Gui.setScreen` for vanilla `KeyBindsScreen` (including from
    `TitleScreen` when no world is loaded) with return-to-parent `ControlsScreen`.
  - Raw SDL3 scancode and mouse-button (`0..31`) capture in `HOOK_INPUT` without
    click-through.
  - `Ui.text_edit` autocomplete flags (`NO_HISTORY`, `KEEP_FOCUS_ON_SUBMIT`),
    caret byte offset, and inline syntax-highlight spans.
  - No fake hardcoded keybind list or direct `options.txt` file edit is used;
    while unsynced, the screen displays an explicit empty-state notice.

## Search Syntax

- `jump` - Case-insensitive match on binding name (default component).
- `name:jump` - Explicit binding name filter (or `key.keyboard.*` in Free Keys).
- `category:movement` - Filter by localized category label.
- `key:space` - Filter by localized bound key label (excludes unbound bindings).
- `key:"left button"` - Quote terms containing spaces or quotes using `"`, `'`,
  or `` ` ``.
- `category:movement jump` - Combine multiple terms in any order (logical AND).
- **Shortcuts:** Auto-focused on open, `Ctrl+F` to focus, right-click or `x` to
  clear, `Up`/`Down`/`PageUp`/`PageDown`/`Enter` or click/scroll for
  autocomplete, first `Escape` blurs search, second `Escape` closes the screen.

## Client Commands

All subcommands run locally on the client and are never sent to the server:

- `/controlling` (or `/controlling open`, `/controlling keys`) - Open the Key Binds screen.
- `/controlling reload` - Reload cached localization labels.
- `/controlling status` - Log host-sync and catalog counts.
- `/controlling help` - Log command usage.

## Build and Test

```sh
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o controlling.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-db-dir>
```

## License and Attribution

Licensed under `MIT` (see `LICENSE`). Verbatim upstream licenses are preserved
in `LICENSE-UPSTREAM` (Controlling) and `LICENSE-SEARCHABLES` (Searchables).
Full provenance, pinned commit SHAs, and asset audit notes are in
`THIRD_PARTY_NOTICES.md`.
