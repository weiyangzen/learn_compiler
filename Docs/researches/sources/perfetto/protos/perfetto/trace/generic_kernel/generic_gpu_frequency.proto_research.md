# Research: sources/perfetto/protos/perfetto/trace/generic_kernel/generic_gpu_frequency.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/generic_kernel/generic_gpu_frequency.proto`
Small generic-kernel schema for GPU frequency changes. `GenericGpuFrequencyEvent` normalizes to `gpu_id` plus `frequency_khz`, giving a portable alternative to vendor/ftrace-specific GPU freq events. Integration is by build packaging only in this prompt; risk is coexistence with multiple semantically similar GPU frequency protos.
