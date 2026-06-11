# Research: sources/perfetto/protos/perfetto/trace/gpu/gpu_mem_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/gpu_mem_event.proto`
High-level GPU memory total event emitted by Android’s `GpuService`. `GpuMemTotalEvent` mirrors the kernel-side ftrace version with `gpu_id`, `pid`, and `size`. Integration role is cross-source memory reporting; consumers may need to reconcile duplicate concepts from userspace and kernel sources.
