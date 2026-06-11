# Research: sources/perfetto/ui/src/base/keyboard_layout_map.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/keyboard_layout_map.ts`
- Purpose: thin wrapper around the browser Keyboard API’s layout map.
- Important symbols: `KeyboardLayoutMap`, `NotSupportedError`, `nativeKeyboardLayoutMap`.
- Dependencies: `window.navigator.keyboard`.
- Integration role: enables layout-aware key glyph lookup when supported.
- Risks: wrapper depends on insecure-context/browser support quirks and uses relaxed typing for missing DOM definitions.
- Study notes: explicitly throws `NotSupportedError` rather than leaking browser-specific failures for unsupported environments.
