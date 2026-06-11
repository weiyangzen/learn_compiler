# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_interned_data.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_interned_data.pz.rs`
Manual extension of the base `InternedData` message for compute-kernel metadata. It adds `compute_kernels` and `compute_arg_names` at high field numbers `1000` and `1001`. Integration role is low-level interning support for render-stage/compute traces.
