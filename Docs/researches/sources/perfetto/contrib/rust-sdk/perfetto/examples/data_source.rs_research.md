# Research: sources/perfetto/contrib/rust-sdk/perfetto/examples/data_source.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/data_source.rs`
Example program for defining and running a custom data source through the safe Rust wrapper. It demonstrates manual protobuf config decoding, lifecycle callbacks, incremental-state handling, async stop postponement via `StopGuard`, packet construction with nested test payloads, and explicit flush on stop completion. Risks are example-style shortcuts: `panic!` on decode errors, infinite loop, fixed instance tables, and heavy mutex use in callbacks.
