# Research: sources/perfetto/src/trace_processor/importers/perf/perf_invocation.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_invocation.h`
Purpose: declares the invocation/session abstraction over one perf file’s attr set. Important symbols: nested `Builder`, `FindAttrForEventId`, `FindAttrForRecord`, event-name setters, build-ID lookup, `needs_pc_adjustment`, `SetIsSimpleperf`, and `HasPerfClock`. Dependencies/integration: shared by the tokenizer and later record parser layers. Risks/study notes: the type intentionally does not equal a single `perf_session_id`; multiple sampling streams can live inside one `PerfInvocation`, which matters when reasoning about counters and event naming.
