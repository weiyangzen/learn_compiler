# Research: sources/perfetto/ui/src/frontend/help_modal.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/help_modal.ts`
- Purpose: modal that documents keyboard/mouse controls and registered command hotkeys.
- Important symbols/config: `toggleHelp`, fallback `EnglishQwertyKeyboardLayoutMap`, `KeyMappingsHelp`, and rendering of `HotkeyGlyphs`/`Keycap`.
- Dependencies/integration: uses `nativeKeyboardLayoutMap` when available, falls back on QWERTY mapping, and introspects `AppImpl.instance.commands.getCommands()`.
- Risks/study notes: command table is generated dynamically from default hotkeys, so it reflects current registration state. It treats `SecurityError` as an expected browser limitation for keyboard layout APIs.
