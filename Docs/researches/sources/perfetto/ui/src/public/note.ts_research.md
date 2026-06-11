# Research: sources/perfetto/ui/src/public/note.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/note.ts`
- Purpose: public API for point notes and span notes on the timeline.
- Important symbols: `NoteManager`, `AddNoteArgs`, `AddSpanNoteArgs`, `Note`, `SpanNote`.
- Integration role: lets plugins/core create annotated markers/ranges independent of selection or track data.
- Risk/study note: comments mention overriding by id and auto-assigned monotonic ids; typo `previosly` indicates comment-only rough edges.
