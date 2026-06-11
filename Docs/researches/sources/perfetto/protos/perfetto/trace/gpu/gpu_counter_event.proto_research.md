# Research: sources/perfetto/protos/perfetto/trace/gpu/gpu_counter_event.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/gpu/gpu_counter_event.proto`
Schema for GPU counter samples, supporting two descriptor modes: global `GpuCounterDescriptor` or sequence-scoped `InternedGpuCounterDescriptor`. `GpuCounterEvent` holds descriptor reference plus repeated `GpuCounter` values and optional `gpu_id`; `InternedGpuCounterDescriptor` wraps descriptor plus optional GPU id. Risk/study: the comments make clear that global counter ids require producer coordination, while interned descriptors avoid that.
