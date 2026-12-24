# Controlling Parity Manifest

Exhaustive parity audit against upstream **jaredlll08/Controlling** `26.4` at
pinned commit `037aa4e93654a02b9416547fe402fa3a401d8a8f` (branch `26.4.1`,
2026-12-19, Minecraft `26.4.1`, `MIT`, license blob
`6432d5b41176c00f4971a2b0a1e27034c7731eb4`) and its required search library
**jaredlll08/Searchables** `1.0` at pinned commit
`f572d3f03adee120260d8abf3735ba91705f5837` (branch `26.4.1`, 2026-12-19,
Minecraft `26.4.1`, `MIT`, license blob
`a3908b933ad2f12fdd9fed83f4bb6de646dd6c08`).

This is an **unofficial Marrow port** targeting standalone vanilla Minecraft
`26.4.1` (audited against Marrow `0.3.6`, snapshot `f2ab81b0`,
`SDK_SCHEMA_HASH = 0x04393F27529464E3`).

## Summary

| Surface | Upstream count | `done` | `blocked` | `todo` | Notes |
|---|---:|---:|---:|---:|---|
| 1. Blocks | 0 | 0 | 0 | 0 | Client-only utility mod |
| 2. Items | 0 | 0 | 0 | 0 | Client-only utility mod |
| 3. Creative tabs | 0 | 0 | 0 | 0 | None |
| 4. Recipes | 0 | 0 | 0 | 0 | None |
| 5. Data & worldgen | 0 | 0 | 0 | 0 | None |
| 6. Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | None |
| 7. GUIs, HUDs, tooltips & search | 15 | 2 | 13 | 0 | Full Blood engine + native `kit_vanilla` screen built & tested; live host wiring awaits `GAP-CTRL-01..06` |
| 8. Keybinds | 0 | 0 | 0 | 0 | Registers no own keybinds; uses `Ctrl+F`, `Escape`, `Up`/`Down`, `PageUp`/`PageDown`, `Enter` inside the screen |
| 9. Commands | 0 (+1 port) | 1 | 0 | 0 | Client-only `/controlling [open\|keys\|reload\|status\|help]` |
| 10. Config | 0 | 0 | 0 | 0 | Upstream has zero config files; keybinds persist in vanilla `options.txt` via `Options.save()` |
| 11. Networking | 0 | 0 | 0 | 0 | Pure client-side |
| 12. Visuals & rendering | 2 icons (omitted) | 1 | 0 | 0 | Zero Mojang-derived art; all UI uses `kit_vanilla` 9-slice bevels (see `THIRD_PARTY_NOTICES.md`) |
| 13. Audio | 0 | 0 | 0 | 0 | No custom sounds |
| 14. Localization | 25 + 27 (`options.search`) | 1 | 1 | 0 | 28 merged `assets/controlling/lang/*.json` files (287 entries) packed in `MLOC2`; active-locale & vanilla-key fallback awaits `GAP-TOP-07` |
| 15. Cross-mod interop / API | 2 | 0 | 2 | 0 | Marrow `TBL_KEYBIND` bindings + modifier/context support await `GAP-TOP-09`, `GAP-CTRL-01`, `GAP-CTRL-02` |
| 16. Security & persistence invariants | 5 | 2 | 3 | 0 | Parser fuzzing, zero-alloc budgets, no ghost screen, no HUD leak done; live `options.txt` & `TitleScreen` E2E await `GAP-CTRL-01..07` |

**Release gate:** `v0.0.1` is **not** tagged while any row is `blocked`.

## 7. GUIs, HUDs, Tooltips, and Search

| ID | Feature | Upstream source | Port implementation | Status |
|---|---|---|---|---|
| GUI-01 | Replace vanilla `KeyBindsScreen` when opened from `ControlsScreen` (in-world `PauseScreen` and `TitleScreen` before a world loads) | `OpenGuiMixin.java` (`Gui.setScreen`), `ClientEventHandler.java` | Screen ready in `screen.blood`; `/controlling` opens live in-world | `blocked:GAP-CTRL-01,GAP-CTRL-04` |
| GUI-02 | Return cleanly to parent `ControlsScreen` on `Done`/`Escape`, keep singleplayer paused, render menu background on `TitleScreen` | `OptionsSubScreen.onClose`, `NewKeyBindsScreen.java` | `Done` and two-step `Escape` close `MarrowScreen` live in-world | `blocked:GAP-CTRL-04` |
| GUI-03 | Native `Key Binds` screen layout (centered title, search bar, single recessed scrollable well, chunky scrollbar, 2x2 footer grid, HUD exclusion rect, integer pixel grid) | `NewKeyBindsScreen.java`, `NewKeyBindsList.java` | `screen.blood` (`kit_vanilla`, verified live at `1280x720` and `3440x1440`; populated rows verified on `SimHost`) | `blocked:GAP-CTRL-01` |
| GUI-04 | Searchables query syntax (`name` default, `category:`, `key:`, quoted `'`, `"`, `` ` ``, unclosed quotes, multi-token AND, case-insensitive, `a:b:c` and ``name:`on`a`` handling), inline `FormattingVisitor` colors (`#669BBC`, `#EECC77`, `#FF0000` underlined), and mid-string caret-aware autocomplete (`Up`/`Down`/`PageUp`/`PageDown`/`Enter`/click/wheel, max 7 rows, centering) | `SLScanner`, `SLParser`, `ContextVisitor`, `FormattingVisitor`, `CompletionVisitor`, `AutoComplete`, `AutoCompletingEditBox` | Complete in `search.blood`, `model.blood`, `screen.blood`; live `Ui.text_edit` typing, auto-focus, dropdown click, and `x` clear verified; caret/history/span flags await core | `blocked:GAP-CTRL-06` |
| GUI-05 | Search bar auto-focus, `Ctrl+F` focus, right-click quick-clear (+ `x` button), and two-step `Escape` (1st blurs search, 2nd closes) | `NewKeyBindsScreen.java`, `AutoCompletingEditBox.java` | `screen.blood`, `lib.blood` (verified in `SimHost` and live `26.4.1` E2E) | `done` |
| GUI-06 | `DisplayMode` filters: `ALL`, `NONE` (`Show Unbound` / `Show All`), `CONFLICTING` (`Show Conflicts` / `Show All`) | `DisplayMode.java`, `NewKeyBindsScreen.java` | `model.blood` (`DisplayMode`), `screen.blood` (note: compares `(key_type, code)` instead of bare `code` to fix the SDL3 `MOUSE_BUTTON_4 == 4 == KEY_A` false collision) | `blocked:GAP-CTRL-01` |
| GUI-07 | `SortOrder` cycling (5 modes): `NONE`, `AZ`, `ZA`, `KEY_AZ` (tie-break name asc), `KEY_ZA` (tie-break name desc); strips category headers while filtered/sorted | `SortOrder.java`, `NewKeyBindsScreen.java` | `model.blood` (`SortOrder`, `cmp_keybind_by_order`), `screen.blood` | `blocked:GAP-CTRL-01` |
| GUI-08 | Category headers in `KeyMapping.compareTo` order (`Category.SORT_ORDER`, `order`, localized name); hides categories whose translation key ends with `.hidden` | `NewKeyBindsList.java` (`shouldShow`, `CategoryEntry`) | `model.blood` (`cmp_keybind_vanilla`, `is_category_hidden`), `screen.blood` | `blocked:GAP-CTRL-01` |
| GUI-09 | `FreeKeysList` (`Toggle Free` / `Available Keys`): excludes `UNKNOWN`, `key.keyboard.world*`, and bound keys; sorted by display name; `<name> - <code>` + tooltip-style display-name badge; disables `Sort`, `Show Unbound`, `Show Conflicts`, `Reset Keys`; searchable by `input.getName()` | `FreeKeysList.java`, `NewKeyBindsScreen.PRESS_FREE` | `model.blood`, `screen.blood` (verified on `SimHost`; live button-disable verified in E2E) | `blocked:GAP-CTRL-01,GAP-CTRL-03` |
| GUI-10 | Keybind capture: click row button -> `> label <` (yellow chevrons, white underlined label) -> capture next keyboard key (all SDL3 scancodes, ignoring non-Escape `UNKNOWN`), mouse button (LMB/RMB/MMB/Mouse 4..8+), or `Escape` to unbind; suppresses global `F2`/`F11` and click-through | `KeyBindsScreen.java`, `IPlatformHelper.java`, `NewKeyBindsScreen.java` | `model.blood` (`ctrl_begin_capture`, `ctrl_capture_*`), `screen.blood` | `blocked:GAP-CTRL-01,GAP-CTRL-02,GAP-CTRL-03,GAP-CTRL-05` |
| GUI-11 | Modifier-chord capture (press+release) and conflict-context awareness (`InGame`, `Gui`, `Universal`, `Any`) for modifier-capable bindings | `NeoForgePlatformHelper.java`, `IPlatformHelper.java` | `model.blood` (`CaptureState`, `KeyContext`, `KEYMOD_*`) | `blocked:GAP-CTRL-01,GAP-CTRL-02,GAP-CTRL-05,GAP-TOP-09` |
| GUI-12 | Real-time conflict detection: `3px` yellow/gold marker bar, `[ key ]` yellow/gold brackets, hover tooltip showing category + `controls.keybinds.duplicateKeybinds` comma-separated peer names (including `.hidden` peers) | `NewKeyBindsList.KeyEntry.refreshEntry` | `model.blood` (CSR `ConflictMatrix`), `screen.blood` (plain-measured segmented glyph runs + `mc_tooltip_sdk`) | `blocked:GAP-CTRL-01,GAP-CTRL-02` |
| GUI-13 | Per-row `Reset` button (disabled when `isDefault`) and `Reset Keys` -> `Confirm?` two-click reset-all (disabled when all default or `showFree`), calling `KeyMapping.resetMapping()` and `Options.save()` | `NewKeyBindsList.java`, `NewKeyBindsScreen.PRESS_RESET`, `DisplayableBoolean.java`, `OptionsSubScreen.removed` | `model.blood` (`ctrl_reset_one`, `ctrl_press_reset_all`, `KeybindMutation`), `screen.blood` | `blocked:GAP-CTRL-01,GAP-CTRL-02` |
| GUI-14 | Honest unsynced empty state when host keybind mirror is absent (zero fake/hardcoded keybind rows) | Marrow core-first rule | `screen.blood` | `done` |
| GUI-15 | `key:` search excludes unbound entries (matches `ControllingConstants.SEARCHABLE_KEYBINDINGS`) and `Searchables` `VALID_SUGGESTION` / `QUOTE` | `ControllingConstants.java`, `SearchablesConstants.java` | `search.blood`, `model.blood` (unit-tested; live keybind data awaits `GAP-CTRL-01`) | `blocked:GAP-CTRL-01` |

## 9. Commands

| ID | Command | Side | Permission | Behavior | Status |
|---|---|---|---|---|---|
| CMD-01 | `/controlling [open\|keys\|reload\|status\|help]` | Client (`HOOK_CLIENT_COMMAND`) | Local player (0; never sent to server) | Opens `Key Binds` screen (deferring up to 20 ticks for `ChatScreen` close), reloads labels, or logs status/usage; cancels event | `done` |

## 12. Visuals and Rendering

| ID | Asset | Upstream source | Port disposition | Status |
|---|---|---|---|---|
| VIS-01 | `icon.png` (Controlling, Searchables) | `common/src/main/resources/icon.png` | Audited (non-Mojang silhouette), omitted (unused by Marrow runtime); all UI drawn with `kit_vanilla` | `done` |

## 14. Localization

| ID | Surface | Upstream count | Port implementation | Status |
|---|---|---|---|---|
| LOC-01 | `assets/controlling/lang/*.json` | 25 Controlling + 27 Searchables (`options.search`) | 28 merged JSON files (287 entries, 0 em dashes, packed into `MLOC2`); `i18n.blood` with UTF-8 validation and `en_us` fallbacks | `done` |
| LOC-02 | Active non-`en_us` locale selection and vanilla keys (`controls.keybinds.title`, `controls.keybinds.duplicateKeybinds`, `controls.reset`, `controls.resetAll`, `gui.done`, `key.keyboard.unknown`) | `Language.getInstance()` / `I18n` | `i18n.blood` already calls `Assets.localize` for all 19 keys | `blocked:GAP-TOP-07` |

## 15. Cross-Mod Interop / API

| ID | Upstream surface | Port surface | Status |
|---|---|---|---|
| API-01 | Display and rebind other mods' registered keybinds | Marrow `TBL_KEYBIND` entries surfaced in `Options.keyMappings` | `blocked:GAP-TOP-09,GAP-CTRL-01,GAP-CTRL-02` |
| API-02 | Modifier/conflict-context & `IKeyEntry` extension events (`ControllingEvents` / NeoForge events) | `KEYMOD_*` + `KEYCTX_*` modeled in `model.blood`; no Fabric/NeoForge event bus in standalone Marrow (revisit if a Marrow mod needs custom per-row widgets) | `blocked:GAP-TOP-09,GAP-CTRL-01,GAP-CTRL-02` |

## 16. Security and Persistence Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| SEC-01 | Rebound key works in-game immediately and persists in `options.txt` across quit and reload | Awaits live `GAP-CTRL-01`, `GAP-CTRL-02`, `GAP-CTRL-05` | `blocked:GAP-CTRL-01,GAP-CTRL-02,GAP-CTRL-05` |
| SEC-02 | Mouse 4/5+ and unmapped SDL3 scancode capture, `Escape` unbind, and zero click-through to `Done`/`Reset Keys` | Unit-tested in `model_tests.blood`; live E2E awaits core + agent button cap | `blocked:GAP-CTRL-02,GAP-CTRL-05,GAP-CTRL-07` |
| SEC-03 | `TitleScreen` and `PauseScreen` `Options -> Controls -> Key Binds` open + return-to-parent + no ghost screen at `1280x720` and `3440x1440` + demo video | Awaits `GAP-CTRL-04`, `GAP-CTRL-07` | `blocked:GAP-CTRL-04,GAP-CTRL-07` |
| SEC-04 | Fail-closed, bounded, zero-allocation query parsing, matching, conflict matrix, and filtering (no traps on malformed/oversized/deep UTF-8 queries) | `search_tests.blood` (256 fuzz cases + oversized `a:ä` chain + `@budget(max_heap_allocs: 0)`), `model_tests.blood` (64 randomized CSR trials) | `done` |
| SEC-05 | Session-only UI state (no ghost screen on re-init, no HUD leak on closed/foreign screen, mouse ungrabbed, minimal caps `[.Input, .Hud, .Assets]`, no `options.txt` `Fs` access) | `screen_tests.blood` + live `26.4.1` E2E | `done` |
