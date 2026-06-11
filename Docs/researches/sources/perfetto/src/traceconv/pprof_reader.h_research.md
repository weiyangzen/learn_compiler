# Research: sources/perfetto/src/traceconv/pprof_reader.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/pprof_reader.h`
- Purpose: declares the small read-only API around a stored `third_party::perftools::profiles::gen::Profile`.
- Integration notes: this header is effectively test support for `trace_to_profile`/`pprof_builder`, not a streaming parser. The API shape reveals the expected pprof invariants this subtree relies on: string-table indirection, explicit function/location ids, and sample-type indexing.
