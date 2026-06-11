# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/Cargo.toml

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/Cargo.toml`
Manifest for the trace-processor proto extension crate. It mirrors the GPU crate pattern, layering on `perfetto-sdk`, enabling vendored by default, and adding `ureq` as a dev-dependency for the shell example. Integration role is representing trace processor RPC/summary/query schemas in Rust.
