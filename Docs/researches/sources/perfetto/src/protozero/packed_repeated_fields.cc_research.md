# Research: sources/perfetto/src/protozero/packed_repeated_fields.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/packed_repeated_fields.cc`
Purpose: storage management for packed repeated field builders. Important logic: `PackedBufferBase::GrowSlowpath` grows 2x below 64 KiB, then 1.5x, aligning allocations to 4096 bytes; `Reset` drops heap storage and reverts to on-stack storage. Integration/risk notes: performance depends on the stack-buffer fast path; large packed fields incur realloc/copy cost.
