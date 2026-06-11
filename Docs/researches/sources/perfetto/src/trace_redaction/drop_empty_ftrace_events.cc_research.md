# Research: sources/perfetto/src/trace_redaction/drop_empty_ftrace_events.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/drop_empty_ftrace_events.cc`
- Purpose: removes ftrace events whose only remaining fields are `pid` and `timestamp`.
- Important symbols: local `IsFtraceEventEmpty`, `OnFtraceEventBundle`, `DropEmptyFtraceEvents::Transform`.
- Dependencies: `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`.
- Integration role: cleanup pass after other redactions so structurally empty events do not survive.
- Risks/study notes: intentionally does not remove an empty `ftrace_events` bundle itself; bundle-level cleanup must happen elsewhere.
