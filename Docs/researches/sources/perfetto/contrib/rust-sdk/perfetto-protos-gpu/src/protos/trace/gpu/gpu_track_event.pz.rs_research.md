# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_track_event.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_track_event.pz.rs`
Manual extension of base `TrackEvent` for GPU correlation. It introduces `GpuApi`, `GpuCorrelation`, and adds `gpu_correlation` and `gpu_api` fields at `3000` and `3001`. Integration role is augmenting generic track events with GPU submission/wait relationships.
