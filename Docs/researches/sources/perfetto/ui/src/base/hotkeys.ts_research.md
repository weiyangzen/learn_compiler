# Research: sources/perfetto/ui/src/base/hotkeys.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/hotkeys.ts`
- Purpose: type-safe hotkey parsing, formatting, and matching with platform-aware `Mod` behavior.
- Important symbols: `Hotkey` template-literal type, `parseHotkey`, `formatHotkey`, `checkHotkey`, `getPlatform`, `hasModKey`, `modKey`.
- Dependencies: `elementIsEditable` from `dom_utils`, browser `window.navigator.platform`.
- Integration role: centralized hotkey policy for the UI, including “disabled in editable fields unless prefixed with `!`”.
- Risks: `Modifier` union appears inconsistent for `'Ctrl+Alt'` / `'Ctrl+Shift+Alt'` because trailing `+` is missing compared with parser regex. Platform detection via `navigator.platform` is brittle. `compareKeys` uses `event.key`, not physical `code`, so layout-dependent.
- Study notes: `shiftExceptions` relaxes shift matching for symbols that usually require shift on US keyboards.
