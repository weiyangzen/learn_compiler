# Research: sources/perfetto/contrib/rust-sdk/perfetto-derive/Cargo.toml

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/Cargo.toml`
Manifest for the `perfetto-sdk-derive` proc-macro crate. It exposes a proc-macro library, defaults to `vendored`, forwards that feature to `perfetto-sdk`, and depends on `syn`, `quote`, and `proc-macro2` for parsing/generation. Integration role is macro-time instrumentation on top of the safe SDK.
