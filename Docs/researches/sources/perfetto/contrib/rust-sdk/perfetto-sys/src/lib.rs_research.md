# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/src/lib.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/src/lib.rs`
FFI crate root that includes generated or checked-in bindings and documents the safety model. The two tests exercise minimal backend initialization plus `PerfettoTeInit` and `PerfettoDsImplRegister`, using `Once` to share global producer setup. Study note: the crate intentionally stays raw and unsafe; all ergonomic guarantees are deferred to the higher-level crate.
