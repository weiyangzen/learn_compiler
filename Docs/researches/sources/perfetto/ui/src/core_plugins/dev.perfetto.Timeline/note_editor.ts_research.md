# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/note_editor.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/note_editor.ts`
- Purpose: details-side editor for an existing note selection.
- Important symbols/config: `getStartTimestamp` handles `DEFAULT` vs `SPAN`; `NoteEditor` renders timestamp, mutable text, color picker, and remove button.
- Dependencies/integration: operates on `trace.notes` and `NoteSelection`; uses shared UI widgets (`DetailsShell`, `Section`, `Tree`, `TextInput`, `Button`, `Timestamp`).
- Risks/study notes: text input intentionally sets DOM value in `oncreate` instead of binding `value` because frequent rerenders would clobber editing. Unknown note kinds are guarded by `assertUnreachable`.
