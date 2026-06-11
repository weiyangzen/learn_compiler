# Research: sources/perfetto/protos/perfetto/trace/gpu/gpu_render_stage_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/gpu_render_stage_event.proto`
Rich GPU execution-stage schema. Core fields identify event id, duration, queue/stage interned ids, GPU/context/render target/submission info, extra data, Vulkan-specific handles/subpasses, wait dependencies, compute-kernel links, and structured compute launch args; the file also defines deprecated inline specs plus interned types (`InternedGraphicsContext`, `InternedGpuRenderStageSpecification`, `InternedComputeKernel`, `InternedComputeArgName`). This is a major GPU timeline ABI, with risks around deprecated vs interned paths and maintaining correlation IDs across APIs.
