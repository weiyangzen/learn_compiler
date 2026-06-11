# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_frequency_event.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_frequency_event.pz.rs`
Generated schema for GPU-specific frequency events. `GpuFrequencyEvent` duplicates the simple `gpu_id`/`frequency_khz` shape in the GPU namespace. Study note: both generic and GPU-specific frequency event types exist, so callers must choose the intended packet field.
