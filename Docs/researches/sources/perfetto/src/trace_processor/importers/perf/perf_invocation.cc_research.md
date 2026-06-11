# Research: sources/perfetto/src/trace_processor/importers/perf/perf_invocation.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_invocation.cc`
Purpose: builds and queries the mapping from event IDs to `PerfEventAttr` objects for one logical perf invocation, while also storing invocation-level metadata like build IDs and cmdline. Important symbols: `PerfInvocation::Builder::Build`, `FindAttrForRecord`, `ReadEventId`, `SetEventName`, `AddBuildId`, `LookupBuildId`, `SetCmdline`, and `HasPerfClock`. Dependencies/integration: used centrally by `PerfDataTokenizer`; depends on `PerfEventAttr`, `Reader`, `BuildId`, trace storage, and clock enums. Risks/study notes: builder enforces common `sample_id_all` and ID-offset compatibility across attrs, record lookup falls back to `first_attr_` in several cases (including `id == 0`), and group semantics are not reconstructed beyond allocating one `perf_session_id` per attr description.
