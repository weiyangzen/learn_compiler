# Research: sources/perfetto/protos/perfetto/trace/system_info/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/system_info/BUILD.gn`
Purpose: declares system-info protos for hardware inventory. Important config: sources are `cpu_info.proto`, `gpu_info.proto`, `interrupt_info.proto`; no explicit deps. Integration role: build target for device-info packets. Risk/study note: unlike stats, these are mostly descriptor-style metadata.
