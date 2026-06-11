# Research: sources/perfetto/contrib/rust-sdk/perfetto/src/protos/mod.rs

Source group: `group-007459-887acb8ea829`
Grouped report: `Docs/researches/groups/group-007459-887acb8ea829_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto/src/protos/mod.rs`
This file defines the protobuf namespace roots and, more importantly, the `pb_enum!`, `pb_msg!`, and `pb_msg_ext!` macros that generate the Rust builder API. Integration-wise every generated `.pz.rs` file depends on these macros, so this is the schema codegen runtime. The main risk is macro expressiveness: it collapses many protobuf scalar kinds into a coarse `primitive` bucket, which can mis-encode `sint`/`sfixed`-style fields, and it contains duplicated `@decl` matcher typos for float/double declaration generation.
