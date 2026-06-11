# Research: sources/perfetto/ui/src/core/note_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/note_manager.ts`
- Purpose: in-memory CRUD for point notes and span notes.
- Important symbols/config: `addNote`, `addSpanNote`, `changeNote`, `removeNote`, `notes` map; ids default to `note_N`; colors default via `randomColor()`.
- Dependencies/integration: `TraceImpl` wires `onNoteDeleted` back into `SelectionManager` so deleting a selected note clears selection.
- Risks/study notes: no persistence here; persistence is handled by state serialization. `_lastNodeId` is monotonic only within one manager instance, so restored notes with custom ids do not update the counter.
