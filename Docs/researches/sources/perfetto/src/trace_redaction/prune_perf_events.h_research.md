# Research: sources/perfetto/src/trace_redaction/prune_perf_events.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/prune_perf_events.h`
- Purpose: declares perf-sample pruning transform with pluggable pid filter.
- Important symbols: `class PrunePerfEvents`, `emplace_filter`, private `OnPerfSample`.
- Dependencies: `filtering.h`, `trace_redaction_framework.h`, `TracePacket` pbzero.
- Integration role: specialized transform for profiling data sources.
- Risks/study notes: absence of a default filter means misconfigured instances can crash/assert rather than fail gracefully.
