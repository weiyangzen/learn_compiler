# Research: sources/perfetto/src/trace_processor/core/common/duplicate_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/duplicate_types.h`
- Defines duplicate-state type tags for dataframe columns.
- Important symbols: `NoDuplicates`, `HasDuplicates`, `DuplicateState`.
- Dependencies: `core::TypeSet`.
- Integration role: compile-time/runtime trait token used in column specs and planning.
- Risks/study notes: intentionally binary distinction only; no gradation between “unknown” and “known duplicates”.
