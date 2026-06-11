# Research: sources/perfetto/src/trace_processor/util/json_args.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/json_args.h`
Purpose: small declaration surface for JSON-to-args flattening. Key API is `AddJsonValueToArgs(...)` with explicit iterator, input bounds, key prefixes, storage, and bound inserter. Integration role: lets importers flatten JSON lazily without building a DOM first. Study note: header documents the requirement that `flat_key` and `key` are non-empty prefixes.
