# Research: sources/perfetto/src/perfetto_cmd/perfetto_cmd_state.proto

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/perfetto_cmd_state.proto`
- Purpose: persistent/simple state schema for tracking upload timing and byte counts.
- Important symbols: `PerfettoCmdState` with global `first_trace_timestamp`, `last_trace_timestamp`, `total_bytes_uploaded`, and repeated `PerSessionState` entries keyed by `session_name`.
- Dependencies/integration: built into generated C++ via `perfetto_proto_library("protos_@TYPE@")`; presumably used by unseen persistence/reporting code, but only schema is visible here.
- Risks/study notes: proto2 optional fields mean absent vs zero is meaningful; field numbering inside `PerSessionState` is non-sequential in source order (`3` precedes `2`) but wire-compatible.
