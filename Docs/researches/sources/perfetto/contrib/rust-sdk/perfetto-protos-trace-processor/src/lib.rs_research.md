# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/lib.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/lib.rs`
Crate root for trace-processor proto bindings. Like the GPU crate, it re-exports protobuf macros and exposes `pub mod protos`, with `clippy::module_inception` allowed for schema layout compatibility. It contains no runtime logic itself.
