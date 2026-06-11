# Research: sources/perfetto/contrib/rust-sdk/perfetto/Cargo.toml

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/Cargo.toml`
Manifest for the safe-ish Rust SDK layer. It depends on `perfetto-sdk-sys`, `bitflags`, `paste`, and `thiserror`, exposes examples, and forwards the `vendored` feature to the sys crate while also defining an `intrinsics` feature. Integration role is the main public crate consumed by docs, examples, and extension crates.
