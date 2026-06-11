# Research: sources/perfetto/src/tracing/core/null_trace_writer_unittest.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/null_trace_writer_unittest.cc`
- Purpose: verifies API contract for `NullTraceWriter`, including packet creation, explicit finish after taking the stream writer, and flush callback behavior.
- Important symbols: death test `NewTracePacketTakeStreamWriterNoFinish`; stress loops over many packets.
- Dependencies: protozero stream writer, test utils.
- Integration role: preserves writer lifecycle expectations even for the null implementation.
- Risks surfaced: unfinalized previous packet is a hard DCHECK violation.
