# Research: sources/perfetto/src/trace_redaction/broadphase_packet_filter.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/broadphase_packet_filter.cc`
- Purpose: performs coarse field-level packet filtering before narrower transforms run.
- Important symbols: `BroadphasePacketFilter::Transform`, `OnFtraceEvents`, `OnFtraceEvent`.
- Dependencies: `Context.packet_mask`, `Context.ftrace_mask`, `proto_util`, pbzero `TracePacket`, `FtraceEventBundle`, `FtraceEvent`.
- Integration role: strips disallowed top-level packet fields and disallowed ftrace event subfields early to reduce downstream work and retained sensitive data.
- Risks/study notes: requires both masks to be non-empty; unknown/out-of-range field IDs are dropped by default; when `kFtraceEvents` is kept, bundle metadata survives even if individual event payload fields are removed.
