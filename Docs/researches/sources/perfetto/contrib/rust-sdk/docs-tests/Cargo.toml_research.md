# Research: sources/perfetto/contrib/rust-sdk/docs-tests/Cargo.toml

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/docs-tests/Cargo.toml`
Private crate manifest dedicated to compiling documentation examples. It depends on the main SDK, derive macros, GPU proto extensions, and `tracing` integration pieces, but is marked `publish = false`. Study note: this is a cheap regression net for docs syntax and API drift, not runtime behavior.
