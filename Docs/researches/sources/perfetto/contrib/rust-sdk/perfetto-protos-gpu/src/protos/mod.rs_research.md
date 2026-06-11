# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/mod.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/mod.rs`
Top-level GPU proto namespace. It publishes `common`, `config`, and `trace` subtrees and suppresses `clippy::module_inception` for the `trace` module layout. Integration-wise this is the crate’s main API surface.
