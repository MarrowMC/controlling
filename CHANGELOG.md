# Changelog

All notable changes to this unofficial Marrow port of Controlling are recorded
here.

## Unreleased

Initial clean-room Blood port in progress; `v0.0.1` is held until Marrow core
lands `GAP-CTRL-01..GAP-CTRL-07`, `GAP-TOP-07`, and `GAP-TOP-09` (see
`PARITY.md`).

### Highlights

- Implemented the zero-allocation Searchables query, formatter, and autocomplete
  engine (`search.blood`) and Controlling keybind model, CSR conflict matrix,
  filters, 5-mode sort, free-keys list, and capture state machine
  (`model.blood`).
- Added the native `kit_vanilla` `Key Binds` screen (`screen.blood`),
  `/controlling` client command (`lib.blood`), and 28 merged locale files
  (`assets/controlling/lang/*.json`, 287 entries).
