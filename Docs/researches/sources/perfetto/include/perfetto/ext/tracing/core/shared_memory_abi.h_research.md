# Research: sources/perfetto/include/perfetto/ext/tracing/core/shared_memory_abi.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/shared_memory_abi.h`
Core stable binary ABI for shared-memory tracing buffers. It defines page/chunk layout, chunk states, bit-level header encodings, `ChunkHeader` packet metadata, `Chunk` helpers, and atomic state transition APIs for partitioning/acquiring/releasing pages and chunks. This is the most ABI-sensitive file in the group: explicit-size types, little-endian assumption, fixed constants, and memory-order comments all matter, and any layout drift would break producer/service interop across versions.
