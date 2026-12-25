# Changelog

All notable changes to this unofficial Marrow port of Controlling are recorded here.

## 2026-12-26 v0.0.2

### Highlights

- **Mod Menu Icon and Metadata**: Controlling now displays its 64x64 key icon, full description, author credits, and upstream, Modrinth, and CurseForge links in Mod Menu, with the Configure button opening the Key Binds screen and returning cleanly on Done or Escape. ([#2](https://github.com/MarrowMC/controlling/pull/2))
- **Command Tab-Completion**: Added declarative client command registration for `/controlling` and its `open`, `keys`, `reload`, `status`, and `help` subcommands. ([#2](https://github.com/MarrowMC/controlling/pull/2))

### Mod Menu & Commands

#### Improvements

- Added `assets/controlling/icon.png` (64x64 RGBA PNG resized from upstream Controlling's MIT-licensed `icon.png`) and set `icon`, `contributors`, `links`, and an updated `description` in `marrow.blood`, bumping `sdk` to `^0.3.8`. ([#2](https://github.com/MarrowMC/controlling/pull/2))
- Declared the client-side `controlling` command tree in `marrow.blood` (`commands:`) for `open`, `keys`, `reload`, `status`, and `help`. ([#2](https://github.com/MarrowMC/controlling/pull/2))
- Refined `SCREEN_EVENT_OPEN_CONFIG` handling in `lib.blood` to match `Core.command_text()` as well as `target_mod_hash` and set `SCREEN_FLAG_PAUSE` only when `SCREEN_EV_IN_WORLD` is active. ([#2](https://github.com/MarrowMC/controlling/pull/2))

#### Bug fixes

- Deferred `Ui.close_local_screen()` after clicking `Done` to the start of the next frame or client tick so the same click cannot pass through into an overlapping `Done` button on a parent screen such as Mod Menu. ([#2](https://github.com/MarrowMC/controlling/pull/2))

**Full Changelog**: https://github.com/MarrowMC/controlling/compare/v0.0.1...v0.0.2

## 2026-12-25 v0.0.1

### Highlights

- **Seamless Key Binds Replacement**: Open `Options... -> Controls... -> Key Binds...` from either the title screen or the pause menu to use Controlling over Minecraft's blurred background, and return straight to `Controls` on `Done` or `Escape`. You can also open it directly with `/controlling` or from Mod Menu. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- **Searchables Syntax and Autocomplete**: Find bindings by name, `category:`, or `key:` with inline syntax highlighting, quoted multi-word terms, and a 7-row caret-aware autocomplete dropdown. Press `Ctrl+F` to focus, right-click or press `x` to clear, and press `Escape` twice to blur and then close. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- **Filters, Sorting, and Available Keys**: Filter to `Show Conflicts` or `Show Unbound`, cycle all 5 sort orders (`None`, `A->Z`, `Z->A`, `Key A->Z`, `Key Z->A`), or click `Toggle Free` to list and search every unbound keyboard and mouse key from Minecraft's 255 known keys. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- **Live Rebinding and Conflict Tooltips**: Rebind vanilla and Marrow mod `TBL_KEYBIND` entries to any SDL3 keyboard key, mouse button (including Mouse 4 and Mouse 5+), or modifier chord, or press `Escape` to unbind without closing the screen. Conflicts show yellow or gold brackets, a `3px` marker bar, and a hover tooltip listing every conflicting binding, with per-row `Reset`, two-click `Reset Keys` -> `Confirm?`, and automatic `options.txt` saving. ([#1](https://github.com/MarrowMC/controlling/pull/1))

### Key Binds Screen & Search

#### Improvements

- Added a clean-room, zero-allocation Searchables scanner, bounded-depth parser, predicate compiler, formatter, quoting rules (`"`, `'`, `` ` ``), Unicode case-folding, and centered 7-row autocomplete state machine in `search.blood`. ([`63a9e0c`](https://github.com/MarrowMC/controlling/commit/63a9e0c037b226412c1bfb02052d7e0769a3fb9a))
- Added the native `kit_vanilla` dark-slate 9-slice `Key Binds` screen (`screen.blood`) on the integer pixel grid with a single recessed scrollable list well, chunky pixel scrollbar, `Available Keys` tooltip-style badges, and HUD exclusion bounds. ([`63a9e0c`](https://github.com/MarrowMC/controlling/commit/63a9e0c037b226412c1bfb02052d7e0769a3fb9a))
- Wired `HOOK_SCREEN_LIFECYCLE` (`on_screen_lifecycle`) to synchronously replace exact vanilla `KeyBindsScreen` opens on both `TitleScreen` and `PauseScreen` with `SCREEN_REPLACE_RETURN_TO_PARENT | SCREEN_REPLACE_MENU_BG` (plus `SCREEN_REPLACE_PAUSE` when pausing), honor `Ui.is_screen_suspended()`, and support `SCREEN_EVENT_OPEN_CONFIG` (`has_config_screen: true`). ([#1](https://github.com/MarrowMC/controlling/pull/1))
- Wired `Ui.text_edit` with `EDIT_FLAG_NO_HISTORY | EDIT_FLAG_KEEP_FOCUS_ON_SUBMIT`, `Ui.text_edit_cursor`, `Ui.text_edit_set_cursor` for mid-string autocomplete insertion, and `Ui.text_edit_set_spans` for inline `#669BBC` keys, `#EECC77` terms, and red underlined invalid keys. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- Added `minecraft:ui.button.click` feedback on `SOUND_SOURCE_UI` via `Ui.play_client_sound`, pointer/I-beam cursor hints via `Ui.request_cursor`, wider footer button horizontal padding (`22 px`), and a higher-opacity autocomplete popover background. ([#1](https://github.com/MarrowMC/controlling/pull/1))

### Keybind Sync, Capture & Conflicts

#### Improvements

- Added `host_sync.blood` to mirror `Options.keyMappings` (vanilla and Marrow `TBL_KEYBIND` entries, including `KEYMOD_*` label prefixes and `KEYCTX_*` contexts) and `InputConstants.Key.NAME_MAP` whenever `Input.keybinds_revision()` changes, and to drain `keybind_set`, `keybind_reset`, `keybind_reset_all`, and `keybind_save` through `marrow.InputWrite`. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- Wired `Input.raw_events` in `on_input` to capture all SDL3 keyboard scancodes (including unmapped `code == -1` keys), mouse buttons `1..32` (with click-through suppression), modifier-chord press/release sequences on `TBL_KEYBIND` entries, and `Escape` unbinding without closing the screen. ([#1](https://github.com/MarrowMC/controlling/pull/1))
- Added `DisplayMode` (`All`, `None`, `Conflicting`), 5-mode `SortOrder`, `.hidden` category filtering, `FreeKeysList` (excluding `UNKNOWN`, `key.keyboard.world*`, and bound keys), CSR `ConflictMatrix`, per-row `Reset`, and two-click `Reset Keys` -> `Confirm?`. ([`63a9e0c`](https://github.com/MarrowMC/controlling/commit/63a9e0c037b226412c1bfb02052d7e0769a3fb9a))

#### Bug fixes

- Paired `(key_type, code)` in conflict detection so SDL3 mouse buttons `4..8` never falsely collide with keyboard keys `A..E` (`4..8`). ([`63a9e0c`](https://github.com/MarrowMC/controlling/commit/63a9e0c037b226412c1bfb02052d7e0769a3fb9a))
- Matched vanilla Minecraft `26.4.1` `KeyBindsList$KeyEntry.refreshEntry` by ignoring unmodified vanilla-vs-vanilla default overlaps (such as `F3+<key>` `Category.DEBUG` shortcuts), while continuing to flag every rebound key and every Marrow mod `TBL_KEYBIND` conflict. ([#1](https://github.com/MarrowMC/controlling/pull/1))

### Commands & Localization

#### Improvements

- Added 28 merged locale files under `assets/controlling/lang/` (287 entries: all 25 Controlling locales plus `options.search` from all 27 Searchables locales) and `i18n.blood` loading through `Assets.localize` with active-locale vanilla fallback. ([`63a9e0c`](https://github.com/MarrowMC/controlling/commit/63a9e0c037b226412c1bfb02052d7e0769a3fb9a))
- Added local `CLIENT_MSG_SYSTEM` chat replies for `/controlling reload`, `/controlling status`, and `/controlling help`, plus catalog resync on reload and `MCAT` metadata in `marrow.blood` (requires Marrow `v0.3.8+` / `a7483680+`, `SDK_SCHEMA_HASH = 0x6406B20C1156427D`). ([#1](https://github.com/MarrowMC/controlling/pull/1))

**Note:** Unofficial Marrow port of [jaredlll08/Controlling](https://github.com/jaredlll08/Controlling) `26.4` (`MIT`) and [jaredlll08/Searchables](https://github.com/jaredlll08/Searchables) `1.0` (`MIT`), not made by, endorsed by, or affiliated with Jaredlll08, BlameJared, or Mojang/Microsoft. See `THIRD_PARTY_NOTICES.md` for full attribution and pinned commit hashes.

**Full Changelog**: https://github.com/MarrowMC/controlling/commits/v0.0.1
