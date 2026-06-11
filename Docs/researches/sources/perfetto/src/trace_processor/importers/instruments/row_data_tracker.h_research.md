# Research: sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.h`
- Purpose: declares the row data storage container.
- Important symbols: `IdPtr<T>` and per-entity create/get methods; backing vectors for threads/processes/frames/backtraces/binaries.
- Dependencies: `row.h`.
- Integration role: simple indexed arena for importer-local entities.
- Risks: no const APIs or bounds checks beyond debug assertions; ids are 1-based to reserve `0` as null.
