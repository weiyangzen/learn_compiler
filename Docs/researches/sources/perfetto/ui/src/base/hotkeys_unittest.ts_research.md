# Research: sources/perfetto/ui/src/base/hotkeys_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/hotkeys_unittest.ts`
- Purpose: verifies parsing, matching, editable-field blocking, platform-aware `Mod`, and formatting.
- Important coverage: bare keys, `!` prefix, `Shift`, `Mod` on PC vs Mac, and human-readable output strings.
- Dependencies: `checkHotkey`, `formatHotkey`, `Hotkey`, `parseHotkey`.
- Integration role: protects UI shortcut behavior across platforms.
- Risks: no tests for punctuation/shift-exception keys or `hasModKey`/`modKey`.
- Study notes: editable-field tests use an actual text input to exercise `elementIsEditable`.
