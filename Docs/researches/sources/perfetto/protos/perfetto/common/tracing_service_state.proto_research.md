# Research: sources/perfetto/protos/perfetto/common/tracing_service_state.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/tracing_service_state.proto`
- Purpose: report live tracing-service state, connected producers/data sources, and tracing sessions.
- Important symbols: nested `Producer`, `DataSource`, `TracingSession`; top-level repeated collections plus aggregate counts and `supports_tracing_sessions`.
- Dependencies: imports `data_source_descriptor.proto`.
- Integration role: backing schema for service introspection APIs like `QueryServiceState()`.
- Risks: visibility is caller-UID-sensitive per comments; many fields are diagnostic strings rather than strict machine contracts.
- Study notes: machine-id/name fields show this schema now covers multi-machine tracing via relays.
