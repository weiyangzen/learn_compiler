# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/Cargo.toml

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/Cargo.toml`
Manifest for the GPU-specific proto extension crate. It is a non-proc-macro library layered over `perfetto-sdk`, reusing the SDK’s vendored feature and depending on `paste` plus an example target. Integration role is extending core Perfetto protobuf coverage without bloating the base crate.
