# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/config/trace_config.pz.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/config/trace_config.pz.rs`
This is the largest config schema surface, defining `TraceConfig` plus nested trigger, filter, buffer, producer, incident, report, and builtin-data-source messages and enums. It depends on common clocks/semantic types, `DataSourceConfig`, and `PriorityBoostConfig`, and is the schema emitted by the test `TracingSessionBuilder` and likely by real session setup code. Study it as the control-plane contract; risks are generation drift and the general encoder limitation around scalar-wire-type fidelity for certain field categories.
