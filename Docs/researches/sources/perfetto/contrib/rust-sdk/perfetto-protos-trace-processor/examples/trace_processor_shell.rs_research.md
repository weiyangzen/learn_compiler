# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/examples/trace_processor_shell.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/examples/trace_processor_shell.rs`
Interactive example client for `trace_processor_shell -D` over HTTP protobuf endpoints. It hand-encodes `QueryArgs`, decodes `StatusResult` and `QueryResult` with `PbDecoder`, handles packed enums/varints, reconstructs row batches, and prints a simple SQL REPL. Risks: ad hoc decoding assumes current wire format details, unknown cell types collapse to `Null`, and argument parsing is intentionally minimal.
