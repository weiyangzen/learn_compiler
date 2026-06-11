# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/pb_msg.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/pb_msg.rs`
This is the write-side protobuf encoder around `PbMsgWriter` and `StreamWriter`, including nested-message size patching via `PbMsgSizeField` and helpers like `append_type0_field`, `append_type2_field`, and `append_nested`. It is the core dependency for all generated `pb_msg!` structs and for runtime descriptor/config/packet emission. The implementation is tightly coupled to ProtoZero’s fixed 4-byte nested-length reservation and chunk-patching behavior; study it together with `stream_writer.rs`, and note two risks: a macro-path/schema mismatch where generated primitive signed/fixed/sint fields can be mis-encoded, and a duplicated `@decl` typo for `f32`/`f64` support in `pb_msg!` declaration arms.
