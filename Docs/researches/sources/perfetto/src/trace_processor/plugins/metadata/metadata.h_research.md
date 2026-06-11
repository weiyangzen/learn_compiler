# Research: sources/perfetto/src/trace_processor/plugins/metadata/metadata.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/metadata/metadata.h`
Declares the four metadata functions and their per-function `Context` structs, each owning a generated `ConstCursor` preconfigured with equality filters on relevant columns. Dependencies include dataframe filter specs, metadata tables, and `TraceStorage`. Integration role: codifies cursor reuse as part of function state to avoid reconstructing filters per call. Study note: constructor filter positions (`0`, `1`, `2`) must stay aligned with `SetFilterValueUnchecked` calls in `.cc`.
