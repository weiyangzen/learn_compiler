# Research: sources/perfetto/contrib/rust-sdk/perfetto/examples/tracing_session.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/tracing_session.rs`
Example of end-to-end in-process tracing session setup and trace file export. It builds a `TraceConfig` protobuf with `HeapBuffer`/`PbMsgWriter`, initializes track events and categories, emits instant/scoped events, stops the session, and writes captured bytes to `example.pftrace`. Study note: this shows how the crate’s protobuf builders, producer API, event macros, and tracing-session wrapper fit together.
