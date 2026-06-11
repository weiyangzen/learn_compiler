# Research: sources/perfetto/src/trace_processor/sorter/trace_token_buffer.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer.h`
Purpose: declaration and generic logic for compressed token storage.

Important symbols/configuration: generic `Append`, `Get`, `Extract`, `PastTheEndAllocId`, `FreeMemory`; specialized overloads for `TrackEventData`, `FtraceData`, `TracePacketData`. Maintains per-chunk intern tables for blobs and sequence states.

Dependencies/integration: used exclusively by `TraceSorter` in visible sources.

Risks/study notes: generic `Append` requires 8-byte size/alignment; type mismatches between `Append` and `Extract` are explicitly undefined behavior.
