# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow.h`
Minimal plugin registration header for connected-flow. It exists to expose `RegisterPlugin()` without leaking implementation types. Study note: actual mode/table-function API is private to `_impl.h`.
