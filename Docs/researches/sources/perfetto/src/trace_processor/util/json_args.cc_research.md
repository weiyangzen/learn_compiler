# Research: sources/perfetto/src/trace_processor/util/json_args.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/json_args.cc`
Purpose: flattens JSON into trace-processor args rows by walking objects/arrays and inserting only leaf values. Important functions are `InsertLeaf` and `AddJsonValueToArgs`; the latter uses `json::Iterator`, builds dotted `flat_key`/`key` paths, tracks array indices via `ArgsTracker::BoundInserter`, and skips nulls. Dependencies include `TraceStorage`, `ArgsTracker`, `Variadic`, `StringPool`, and `json_parser.h`; integration role is converting embedded JSON payloads into normalized argument storage. Risks/study notes: object/array roots that contain only nulls return false/no inserts, and the function mutates caller-supplied iterator state.
