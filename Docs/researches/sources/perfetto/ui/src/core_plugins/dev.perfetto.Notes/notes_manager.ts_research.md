# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Notes/notes_manager.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Notes/notes_manager.ts`
- Purpose: simple table view over existing notes with delete buttons.
- Important symbols/config: renders `attrs.trace.notes.notes` map; columns show `id`, `color`, `noteType`, `text`, and a delete action.
- Dependencies/integration/risks: depends only on `TraceImpl` notes collection and button widget. Risks: very thin UX with no editing/filtering/sorting; empty state is plain text rather than a standard empty widget.
