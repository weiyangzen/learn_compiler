# Research: sources/perfetto/src/trace_processor/importers/etm/mapping_version.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/mapping_version.h`
Purpose: value type representing a mapping interval at a creation timestamp, plus optional raw bytes. Important methods are `Contains`, `data`, and `SplitFront`.
Integration: used by target-memory lookup, ETM instruction extraction, and address-space indexing. Study note: empty `TraceBlob` means “mapping known, bytes unavailable”.
