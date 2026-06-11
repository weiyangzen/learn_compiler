# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_render_stage_event.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_render_stage_event.pz.rs`
Large generated schema for GPU render/compute stage tracing. It defines enums for render-stage category and API plus many interned and runtime messages like `InternedComputeKernel`, `InternedGraphicsContext`, `GpuRenderStageEvent`, kernel launch shapes, and extra data/dimensions. This is one of the densest integration points: it supports rich GPU timeline packets, interning, and correlation fields, so schema/version drift would have broad downstream impact.
