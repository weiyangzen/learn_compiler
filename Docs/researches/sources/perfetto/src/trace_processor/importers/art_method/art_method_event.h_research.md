# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_event.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_event.h`
- Purpose: normalized event struct for ART method trace entries.
- Important symbols: `tid`, optional `comm`, interned `method`, action enum `{kEnter,kExit}`, and optional source metadata (`pathname`, `line_number`).
- Integration role: sorter payload shared between tokenizers and `ArtMethodParser`.
- Risks/study notes: no explicit timestamp field because time is assigned by the tokenizer at stream-push time.
