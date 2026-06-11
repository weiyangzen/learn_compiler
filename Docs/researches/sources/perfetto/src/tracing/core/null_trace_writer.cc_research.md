# Research: sources/perfetto/src/tracing/core/null_trace_writer.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/null_trace_writer.cc`
- Purpose: no-op `TraceWriter` implementation that accepts trace-packet API usage without producing output.
- Important symbols: ctor initializes null scattered stream and pre-finalized root packet; `NewTracePacket`, `FinishTracePacket`, `Flush`, `writer_id`, `written`, `drop_count`.
- Dependencies: protozero scattered null delegate/stream, `TracePacket` pbzero.
- Integration role: sink for tests or disabled/placeholder paths that still need syntactically valid writer interactions.
- Risks: caller must finalize/take-finish packets correctly; `Flush()` checks no packet is open.
