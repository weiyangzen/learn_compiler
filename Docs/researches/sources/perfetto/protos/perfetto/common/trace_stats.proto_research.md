# Research: sources/perfetto/protos/perfetto/common/trace_stats.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/trace_stats.proto`
- Purpose: detailed statistics about tracing-service internals and buffer behavior.
- Important symbols: `TraceStats.BufferStats`, `WriterStats`, `FilterStats`, `ShadowBufferStats`, flush outcome enum, global counts for producers/sessions/buffers.
- Integration role: diagnostic/health telemetry embedded in traces or query results for service behavior analysis.
- Risks: semantics are subtle and versioned; many counters distinguish mid-trace vs final state, padding vs payload, V1/V2 shadow comparison, and service-discarded vs buffer-overwritten loss.
- Study notes: comments explain how to derive current buffer utilization and histogram bucket semantics, which are easy to misuse if skimmed.
