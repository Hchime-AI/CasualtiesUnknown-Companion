# Changelog

All notable changes to **Casualties: Unknown · Companion Mod (CUCompanion)** are documented in this file.

## [2.2.2] - 2026-12-15

### Added
- **Configurable In-Game Keybinds**: Added a **Keybinds** sub-tab under **Mod UI** in the settings menu (`F4` by default) to rebind, clear, or reset all 7 mod hotkeys (`keyChat`, `keyHistory`, `keyPanel`, `keyApi`, `keySettings`, `dualSwitchKey`, `keyRadial`).
- **Keybind Conflict Guards**: Hotkeys now check `!InputGuard.Capturing` and `GUIUtility.keyboardControl == 0` so single-key bindings do not fire while typing in chat or UI fields.

## [2.2.1] - 2026-12-15

### Fixed
- **Typing `T` in Chat Input**: Fixed `T` closing the chat input window while typing in English (`NativeHudController` now opens chat only when closed, removed `KeyCode.T` from `InputGuard.Passthrough`, and skipped `Input.inputString` on the opening focus frame in `NativeField`).

### Added
- Added MIT `LICENSE`, `CONTRIBUTING.md`, `SECURITY.md`, GitHub issue templates, and configurable `GameDir` MSBuild fallback in `CUCompanion.csproj`.
- Rewrote `README.md` in plain English.

## [2.2.0] - 2026-11-27

### Changed
- Removed uneditable internal prompt leftovers from early testing; replaced with neutral in-universe recovery mechanics.
- Switched default UI language to English.
