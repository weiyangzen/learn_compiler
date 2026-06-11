# Research: sources/perfetto/src/tracing/core/null_trace_writer.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/tracing/core/null_trace_writer.h`
- Purpose: declares the null writer.
- Important symbols: members `delegate_`, `stream_`, `cur_packet_`; overrides for trace writer interface.
- Dependencies: ext tracing `TraceWriter`, protozero root/scattered writer classes.
- Integration role: provides a cheap writer object compatible with normal packet-building code.
- Risks: owns a single reusable packet object; misuse of `TakeStreamWriter()` without `FinishTracePacket()` breaks invariants.
