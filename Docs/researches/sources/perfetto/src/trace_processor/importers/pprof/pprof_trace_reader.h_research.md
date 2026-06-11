# Research: sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.h`
- Purpose: declares `PprofTraceReader` as a `ChunkedTraceReader` specialized for whole-file pprof ingestion.
- Key API: `Parse`, `OnPushDataToSorter`, and private `ParseProfile`.
- State: raw byte buffer, `parsed_any_data_` guard, and pre-interned fallback `StringId`s.
- Study notes: unlike streaming importers, this reader is intentionally whole-buffer/idempotent.
