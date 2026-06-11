# Research: sources/perfetto/protos/perfetto/trace/perfetto/tracing_service_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/perfetto/tracing_service_event.proto`
Service-lifecycle event schema for the Perfetto tracing service. `TracingServiceEvent` has a `oneof event_type` covering start/flush/readback/disable/clone milestones, slow data-source diagnostics via nested `DataSources`, and bugreport seizure markers. Integration role is trace control-plane introspection; study note is that timestamp ordering semantics are documented in comments and matter for consumers.
