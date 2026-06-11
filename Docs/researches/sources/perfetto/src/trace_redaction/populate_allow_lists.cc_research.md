# Research: sources/perfetto/src/trace_redaction/populate_allow_lists.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/populate_allow_lists.cc`
- Purpose: populates allowlist bitmasks controlling broad-phase packet/ftrace retention.
- Important symbols: `PopulateAllowlists::Build`, `context->packet_mask`, `context->ftrace_mask`.
- Dependencies: `TracePacket` and `FtraceEvent` pbzero field-number constants.
- Integration role: configuration/build stage required before `BroadphasePacketFilter`.
- Risks/study notes: policy is hard-coded; comments explicitly note unsupported attribution for DMA/ION-related events and a TODO for `sched_blocked_reason`, so the mask embodies current redaction tradeoffs.
