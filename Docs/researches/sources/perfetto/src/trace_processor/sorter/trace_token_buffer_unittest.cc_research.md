# Research: sources/perfetto/src/trace_processor/sorter/trace_token_buffer_unittest.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer_unittest.cc`
Purpose: tests token buffer round-trips, sharing behavior, large-offset handling, variable-length field encoding, and continued operation after memory compaction.

Important symbols/configuration: covers `TracePacketData`, `TrackEventData`, `FtraceData` with/without `raw_ts`, multiple blobs, sequence-state reuse, many generations, and `FreeMemory`.

Dependencies/integration: creates real `TraceProcessorContext` state to produce sequence generations.

Risks/study notes: tests emphasize that interning and variable-size descriptors must not desynchronize adjacent allocations; `ExtractOrAppendAfterFreeMemory` confirms chunk erasure bookkeeping.
