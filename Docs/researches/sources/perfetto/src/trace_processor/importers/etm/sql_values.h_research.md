# Research: sources/perfetto/src/trace_processor/importers/etm/sql_values.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/sql_values.h`
Purpose: SQL-facing wrapper for decoded instruction-range data. `InstructionRangeSqlValue` carries config ID, ISA, start address, and raw instruction-byte pointers.
Integration: returned by `ElementCursor::GetInstructionRange` for query/extraction paths. Risks/study notes: pointers are only valid while the underlying chunk/mapping storage remains alive.
