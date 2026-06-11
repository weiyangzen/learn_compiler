# Research: sources/perfetto/src/trace_processor/importers/archive/archive_entry.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/archive_entry.h`
- Purpose: declares the sortable archive-member descriptor.
- Important symbols: `name`, `index`, `trace_type`, and `operator<`.
- Integration role: compact cross-reader utility for deterministic archive member scheduling.
- Risks/study notes: `name` participates in ordering, so archive member names can affect parse order among same-priority types.
