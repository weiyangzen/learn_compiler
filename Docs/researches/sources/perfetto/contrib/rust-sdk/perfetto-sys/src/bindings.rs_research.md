# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/src/bindings.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/src/bindings.rs`
Checked-in bindgen output for the public ABI headers. It mirrors constants, opaque structs, `repr(C)` layouts, extern functions, callback signatures, unions, and globals needed by Rust callers when the `bindgen` feature is off. Main risk is header/binding drift: this file must match the shipped headers and linked library version to avoid UB.
