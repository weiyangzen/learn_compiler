# Research: sources/perfetto/src/trace_redaction/redact_ftrace_events.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/redact_ftrace_events.cc`
- Purpose: generic ftrace-event transform that filters events and then optionally rewrites retained event pids.
- Important symbols: `FilterFtraceUsingSuspendResume`, `FilterRss`, `RedactFtraceEvents::Transform`, `OnFtraceEvents`, `OnFtraceEvent`.
- Dependencies: `FtraceEventFilter`, `PidCommModifier`, `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`, `SuspendResume`.
- Integration role: reusable engine for multiple ftrace redaction policies; filter decides event retention, modifier rewrites pid after retention.
- Risks/study notes: requires both `filter_` and `modifier_` to be installed; `OnFtraceEvent` assumes timestamp and pid fields exist via `PERFETTO_DCHECK`; modifier currently only rewrites pid, not nested payload pids.
