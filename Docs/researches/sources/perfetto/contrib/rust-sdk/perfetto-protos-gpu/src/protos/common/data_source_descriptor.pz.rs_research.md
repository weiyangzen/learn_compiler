# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/common/data_source_descriptor.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/common/data_source_descriptor.pz.rs`
Manual extension bindings for extra `DataSourceDescriptor` fields. `pb_msg_ext!` adds `gpu_counter_descriptor` at field `5`, and the `prelude` module re-exports the extension trait for ergonomic imports. Integration role is stitching GPU-only fields onto the base SDK’s generated `DataSourceDescriptor`.
