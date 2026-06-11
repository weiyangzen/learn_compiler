# Research: sources/perfetto/protos/perfetto/trace/gpu/gpu_interned_data.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/gpu_interned_data.proto`
GPU-specific extension definitions for `InternedData`. `GpuInternedData` extends `InternedData` with repeated `InternedComputeKernel` and `InternedComputeArgName` at extension ids `1000-1001`, matching the reserved GPU range. Integration depends on `interned_data.proto` and `gpu_render_stage_event.proto`; ABI risk is extension-number stability.
