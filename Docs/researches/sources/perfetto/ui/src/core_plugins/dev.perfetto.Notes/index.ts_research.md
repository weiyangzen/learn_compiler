# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Notes/index.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Notes/index.ts`
- Purpose: trace plugin that adds a persistent “Notes & markers” tab and note-related commands/hotkeys.
- Important symbols/config: registers tab URI `perfetto.Notes#NotesManager`; commands include temporary span note (`M`), persistent span note (`Shift+M`), and delete selected note (`Delete`).
- Dependencies/integration/risks: integrates `trace.tabs`, `trace.commands`, `trace.selection`, and `trace.notes`. Risk: temporary note uses hard-coded id `__temp__`, so overwrite semantics depend on note-manager behavior outside this file.
