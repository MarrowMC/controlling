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
`26.4.1` (verified against Marrow `0.3.7` post-release snapshot `a7483680`,
`SDK_SCHEMA_HASH = 0x6406B20C1156427D`, including `#404`, `#414`, `#435`,
`#496`, `#499`, and `#608`).

## Summary

| Surface | Upstream count | `done` | `blocked` | `todo` | Notes |
|---|---:|---:|---:|---:|---|
| 1. Blocks | 0 | 0 | 0 | 0 | Client-only utility mod |
| 2. Items | 0 | 0 | 0 | 0 | Client-only utility mod |
| 3. Creative tabs | 0 | 0 | 0 | 0 | None |
| 4. Recipes | 0 | 0 | 0 | 0 | None |
| 5. Data & worldgen | 0 | 0 | 0 | 0 | None |
| 6. Entities, effects, fluids, particles | 0 | 0 | 0 | 0 | None |
| 7. GUIs, HUDs, tooltips & search | 15 | 15 | 0 | 0 | 100% wired to live `Options.keyMappings`, `InputConstants.Key.NAME_MAP`, `HOOK_SCREEN_LIFECYCLE`, `Input.raw_events`, and `Ui.text_edit` |
| 8. Keybinds | 0 | 0 | 0 | 0 | Registers no own keybinds; uses `Ctrl+F`, `Escape`, `Up`/`Down`, `PageUp`/`PageDown`, `Enter` inside the screen |
| 9. Commands | 0 (+1 port) | 1 | 0 | 0 | Client-only `/controlling [open\|keys\|reload\|status\|help]` with local `CLIENT_MSG_SYSTEM` feedback |
| 10. Config | 0 | 0 | 0 | 0 | Upstream has zero config files; keybinds persist in vanilla `options.txt` via `InputWrite.keybind_save` (`Options.save()`) and mod chords in `config/marrow-keybind-mods.txt` |
| 11. Networking | 0 | 0 | 0 | 0 | Pure client-side |
| 12. Visuals & rendering | 2 icons (1 included) | 1 | 0 | 0 | Upstream MIT key icon (64x64 RGBA) + `kit_vanilla` 9-slice UI; zero Mojang-derived art |
| 13. Audio | 0 | 1 | 0 | 0 | Plays vanilla `minecraft:ui.button.click` (`SOUND_SOURCE_UI`, volume `0.25`) on button and suggestion clicks; no custom sound files |
| 14. Localization | 25 + 27 (`options.search`) | 2 | 0 | 0 | 28 merged `assets/controlling/lang/*.json` files (287 entries) in `MLOC2` + active-locale vanilla `Language.getInstance()` fallback (`#404`) |
| 15. Cross-mod interop / API | 2 | 2 | 0 | 0 | Marrow `TBL_KEYBIND` bindings (verified live with `ukusarmorhud`), `KEYMOD_*` chords, `KEYCTX_*` contexts, and Mod Menu `OPEN_CONFIG` |
| 16. Security & persistence invariants | 5 | 5 | 0 | 0 | Verified in 17/17 `marrow test` suites and live headless MC `26.4.1` E2E at `1280x720` and `3440x1440` |

**Parity status:** `100%` (`27` `done`, `0` `blocked`, `0` `todo`).

## 7. GUIs, HUDs, Tooltips, and Search

| ID | Feature | Upstream source | Port implementation | Status |
|---|---|---|---|---|
| GUI-01 | Replace vanilla `KeyBindsScreen` when opened from `ControlsScreen` (in-world `PauseScreen` and `TitleScreen` with `mc.level == null`) | `OpenGuiMixin.java` (`Gui.setScreen`), `ClientEventHandler.java` | `lib.blood` (`on_screen_lifecycle`, `SCREEN_EVENT_OPEN_PRE`, `SCREEN_KIND_KEY_BINDS`, `SCREEN_EV_EXACT_CLASS`, `Ui.replace_opening_screen`) | `done` |
| GUI-02 | Return cleanly to parent `ControlsScreen` on `Done`/`Escape`, keep singleplayer paused, render vanilla blurred panorama/world background | `OptionsSubScreen.onClose`, `NewKeyBindsScreen.java` | `SCREEN_REPLACE_RETURN_TO_PARENT \| SCREEN_REPLACE_MENU_BG \| SCREEN_REPLACE_PAUSE`, `Ui.close_local_screen()`, `Ui.is_screen_suspended()` | `done` |
| GUI-03 | Native `Key Binds` screen layout (centered title, search bar, single recessed scrollable well, chunky scrollbar, 2x2 footer grid with generous button padding, HUD exclusion rect, integer pixel grid, cursor hints) | `NewKeyBindsScreen.java`, `NewKeyBindsList.java` | `screen.blood` (`kit_vanilla`, `FOOTER_BTN_PAD_X = 22`, `Ui.request_cursor`, verified at `1280x720` and `3440x1440`) | `done` |
| GUI-04 | Searchables query syntax (`name` default, `category:`, `key:`, quoted `'`, `"`, `` ` ``, unclosed quotes, multi-token AND, case-insensitive, `a:b:c` and ``name:`on`a`` handling), inline `FormattingVisitor` colors (`#669BBC`, `#EECC77`, `#FF0000` underlined), and mid-string caret-aware autocomplete (`Up`/`Down`/`PageUp`/`PageDown`/`Enter`/click/wheel, max 7 rows, centering, opaque popover) | `SLScanner`, `SLParser`, `ContextVisitor`, `FormattingVisitor`, `CompletionVisitor`, `AutoComplete`, `AutoCompletingEditBox` | `search.blood`, `host_sync.blood` (`build_style_spans`), `screen.blood` (`EDIT_FLAG_NO_HISTORY \| EDIT_FLAG_KEEP_FOCUS_ON_SUBMIT`, `text_edit_cursor`, `text_edit_set_cursor`, `text_edit_set_spans`) | `done` |
| GUI-05 | Search bar auto-focus, `Ctrl+F` focus, right-click quick-clear (+ `x` button), and two-step `Escape` (1st blurs search, 2nd closes) | `NewKeyBindsScreen.java`, `AutoCompletingEditBox.java` | `screen.blood`, `lib.blood` (`Ui.set_focus(search_focus_hash())`) | `done` |
| GUI-06 | `DisplayMode` filters: `ALL`, `NONE` (`Show Unbound` / `Show All`), `CONFLICTING` (`Show Conflicts` / `Show All`) | `DisplayMode.java`, `NewKeyBindsScreen.java` | `model.blood` (`DisplayMode`), `screen.blood` (pairs `(key_type, code)` so SDL3 `MOUSE_BUTTON_4 == 4` never falsely collides with `KEY_A == 4`) | `done` |
| GUI-07 | `SortOrder` cycling (5 modes): `NONE`, `AZ`, `ZA`, `KEY_AZ` (tie-break name asc), `KEY_ZA` (tie-break name desc); strips category headers while filtered/sorted | `SortOrder.java`, `NewKeyBindsScreen.java` | `model.blood` (`SortOrder`, `cmp_keybind_by_order`), `screen.blood` | `done` |
| GUI-08 | Category headers in `KeyMapping.compareTo` order (`Category.SORT_ORDER`, `order`, localized name); hides categories whose translation key ends with `.hidden` | `NewKeyBindsList.java` (`shouldShow`, `CategoryEntry`) | `model.blood` (`cmp_keybind_vanilla`, `is_category_hidden`), `host_sync.blood`, `screen.blood` | `done` |
| GUI-09 | `FreeKeysList` (`Toggle Free` / `Available Keys`): reads all 255 `InputConstants.Key.NAME_MAP` entries; excludes `UNKNOWN`, `key.keyboard.world*`, and bound keys; sorted by display name; `<name> - <code>` + tooltip-style display-name badge; disables `Sort`, `Show Unbound`, `Show Conflicts`, `Reset Keys`; searchable by `input.getName()` | `FreeKeysList.java`, `NewKeyBindsScreen.PRESS_FREE` | `host_sync.blood` (`Input.known_keys` / `known_key_text`), `model.blood`, `screen.blood` | `done` |
| GUI-10 | Keybind capture: click row button -> `> label <` (yellow chevrons, white underlined label) -> capture next keyboard key (all SDL3 scancodes including unmapped `code == -1`, ignoring non-Escape `UNKNOWN`), mouse button (LMB/RMB/MMB/Mouse 4..32), or `Escape` to unbind without closing; suppresses global `F2`/`F11` and widget click-through | `KeyBindsScreen.java`, `IPlatformHelper.java`, `NewKeyBindsScreen.java` | `lib.blood` (`Input.raw_events`, `Core.cancel_event`), `model.blood` (`ctrl_capture_*`), `host_sync.blood` (`InputWrite.keybind_set`) | `done` |
| GUI-11 | Modifier-chord capture (press+release, e.g. `SHIFT + K`) and conflict-context awareness (`InGame`, `Gui`, `Universal`, `Any`) for modifier-capable Marrow `TBL_KEYBIND` bindings | `NeoForgePlatformHelper.java`, `IPlatformHelper.java` | `model.blood` (`CaptureState`, `KeyContext`, `KEYMOD_*`, `format_mod_label`), `host_sync.blood`, `lib.blood` | `done` |
| GUI-12 | Real-time conflict detection: `3px` yellow/gold marker bar, `[ key ]` yellow/gold brackets (matching vanilla `26.4.1` and upstream `ChatFormatting.YELLOW`; gold for modifier-overlap), hover tooltip showing category + `controls.keybinds.duplicateKeybinds` comma-separated peer names (including `.hidden` peers). Matches vanilla `26.4.1` `KeyBindsList$KeyEntry.refreshEntry` by ignoring unmodified vanilla-vs-vanilla defaults (such as `F3+<key>` `Category.DEBUG` bindings) while still flagging every rebound key and every mod `TBL_KEYBIND` conflict. | `NewKeyBindsList.KeyEntry.refreshEntry`, MC `26.4.1` `KeyBindsList$KeyEntry` | `model.blood` (CSR `ConflictMatrix`, `classify_pair_conflict`), `screen.blood` (`mc_tooltip_sdk`) | `done` |
| GUI-13 | Per-row `Reset` button (disabled when `isDefault`) and `Reset Keys` -> `Confirm?` two-click reset-all (disabled when all default or `showFree`), calling `KeyMapping.resetMapping()` and `Options.save()` | `NewKeyBindsList.java`, `NewKeyBindsScreen.PRESS_RESET`, `DisplayableBoolean.java`, `OptionsSubScreen.removed` | `model.blood`, `host_sync.blood` (`InputWrite.keybind_reset`, `keybind_reset_all`, `keybind_save`), `screen.blood` | `done` |
| GUI-14 | Honest loading and no-matches empty states (zero hardcoded or fake keybind rows) | Marrow core-first rule | `screen.blood` | `done` |
| GUI-15 | `key:` search excludes unbound entries and enforces `Searchables` `VALID_SUGGESTION` / `QUOTE` | `ControllingConstants.java`, `SearchablesConstants.java` | `search.blood`, `model.blood` | `done` |

## 9. Commands

| ID | Command | Side | Permission | Behavior | Status |
|---|---|---|---|---|---|
| CMD-01 | `/controlling [open\|keys\|reload\|status\|help]` | Client (`HOOK_CLIENT_COMMAND`) | Local player (0; never sent to server) | Opens `Key Binds` screen (via `Ui.open_local_screen_ex`), reloads labels/catalog, or prints local `CLIENT_MSG_SYSTEM` status/usage; cancels event | `done` |

## 12. Visuals and Rendering

| ID | Asset | Upstream source | Port disposition | Status |
|---|---|---|---|---|
| VIS-01 | `icon.png` (Controlling, Searchables) | `common/src/main/resources/icon.png` | Controlling MIT icon included as 64x64 RGBA `assets/controlling/icon.png` (`icon:` in `marrow.blood`); Searchables icon omitted; all UI drawn with `kit_vanilla` | `done` |

## 13. Audio

| ID | Sound | Source | Trigger | Status |
|---|---|---|---|---|
| AUD-01 | `minecraft:ui.button.click` | Vanilla `SOUND_SOURCE_UI` (vol `0.25`, pitch `1.0`, relative) | Every button click and autocomplete suggestion accept (`Ui.play_client_sound`); verified non-silent via `ALSOFT_DRIVERS=wave` (`max_volume: -12.4 dB`) | `done` |

## 14. Localization

| ID | Surface | Upstream count | Port implementation | Status |
|---|---|---|---|---|
| LOC-01 | `assets/controlling/lang/*.json` | 25 Controlling + 27 Searchables (`options.search`) | 28 merged JSON files (287 entries, 0 em dashes, packed into `MLOC2`); `i18n.blood` with UTF-8 validation and `en_us` fallbacks | `done` |
| LOC-02 | Active non-`en_us` locale selection and vanilla keys (`controls.keybinds.title`, `controls.keybinds.duplicateKeybinds`, `controls.reset`, `controls.resetAll`, `gui.done`, `key.keyboard.unknown`) | `Language.getInstance()` / `I18n` | `i18n.blood` via `Assets.localize` (backed by Marrow `#404` `MLC2` host locale region; refreshed when `keybinds_revision` bumps) | `done` |

## 15. Cross-Mod Interop / API

| ID | Upstream surface | Port surface | Status |
|---|---|---|---|
| API-01 | Display and rebind other mods' registered keybinds | Marrow `TBL_KEYBIND` entries in `Options.keyMappings` (`#435` + `#496`); verified live co-loaded with `ukusarmorhud` (`Toggle Armor Hud`, `64` total bindings) | `done` |
| API-02 | Modifier/conflict-context & Mod Menu entrypoint | `KEYMOD_*` + `KEYCTX_*` wired end to end (`SHIFT + K` verified live); `has_config_screen: true` + `SCREEN_EVENT_OPEN_CONFIG` opens Controlling on the local screen stack. (Fabric/NeoForge Java event-bus hooks `ControllingEvents` are intentionally omitted on standalone Marrow.) | `done` |

## 16. Security and Persistence Invariants

| ID | Invariant | Verification | Status |
|---|---|---|---|
| SEC-01 | Rebound key works in-game immediately and persists in `options.txt` across quit and reload | Live `26.4.1` E2E: `Jump -> J` (`Space` `64.000 -> 64.000`, `J` `64.000 -> 65.249`), `options.txt` verified (`key_key.jump:key.keyboard.j`, `key_key.ukus-armor-hud.toggle:key.mouse.4`), relaunch `J` `64.000 -> 65.249` | `done` |
| SEC-02 | Mouse 4/5+ and unmapped SDL3 scancode capture, `Escape` unbind, and zero click-through to `Done`/`Reset Keys` | `SimHost` (`code = -1, native_code = 257`, Mouse 4, `Escape`, `Shift+J`) + live `26.4.1` E2E (Mouse 4 clicked over `Done` stayed open, `Button 4`, no false conflict with `KEY_A`, `Escape` unbind stayed open) | `done` |
| SEC-03 | `TitleScreen` and `PauseScreen` `Options -> Controls -> Key Binds` open + return-to-parent + no ghost screen at `1280x720` and `3440x1440` + demo video | Live `26.4.1` E2E (`client.screen_widgets` + `marrow mc-driver`) and visually inspected `controlling-demo.webm` keyframes + crops | `done` |
| SEC-04 | Fail-closed, bounded, zero-allocation query parsing, matching, style-span building, conflict matrix, and filtering | `search_tests.blood` (256 fuzz cases + oversized `a:ä` chain + `@budget(max_heap_allocs: 0)`), `model_tests.blood` (64 randomized CSR trials), `screen_tests.blood` | `done` |
| SEC-05 | Session-only UI state (no ghost screen on relaunch/re-init, no HUD leak on closed/foreign/suspended screen, mouse ungrabbed, minimal caps `[.Input, .InputWrite, .Hud, .Assets]`, zero `Fs`/`Host` caps) | `screen_tests.blood` + live `26.4.1` E2E (`0` traps, `0` quarantined, clean exit `0`) | `done` |
