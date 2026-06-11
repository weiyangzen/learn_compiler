# Research: sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.h`
Declares the file nesting tracker, including unnamed-file support and a monotonic `processing_order_`. Integration role is representing wrapper/container relationships and per-trace metadata during import. Study note: `TraceFileTable::Id` is the anchor later used by `ImportLogsTracker`.
