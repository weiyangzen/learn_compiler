# Research: sources/perfetto/contrib/rust-sdk/tracing-perfetto/examples/tracing.rs

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/contrib/rust-sdk/tracing-perfetto/examples/tracing.rs`
Demonstration binary showing how to initialize the layer in in-process or system mode, install it into `tracing_subscriber`, run span/event-producing work, and optionally collect and write `/tmp/trace.pftrace`. `build_trace_config()` is the key configuration path: it uses `PbMsgWriter` and generated config protos to enable the `track_event` data source with the `tracing` category. Risks are mostly operational: in-process mode must explicitly start/stop/flush a session, system mode depends on an external tracing service, and the example uses `expect/unwrap` and a fixed output path.
