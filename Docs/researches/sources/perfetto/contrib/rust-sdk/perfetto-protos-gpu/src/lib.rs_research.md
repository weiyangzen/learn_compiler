# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/lib.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/lib.rs`
Thin crate root for GPU proto bindings. It re-exports `pb_msg`, `pb_msg_ext`, and `pb_enum` from `perfetto-sdk` and exposes `pub mod protos`. Study note: this crate is mostly schema surface; serialization behavior lives in the shared macro/runtime implementation.
