# Research: sources/perfetto/src/trace_processor/importers/perf/perf_event_attr.h

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_event_attr.h`
Purpose: declares the `PerfEventAttr` wrapper API over raw `perf_event_attr`. Important symbols: accessors for type/config/sample format, time/id offsets, `sample_id_size`, `GetOrCreateCounter`, `clock_id`, and event-name mutation. Dependencies/integration: this is the object `PerfInvocation` returns when it resolves a record to its event description. Risks/study notes: the wrapper caches derived offsets once at construction, so any incorrect raw attr interpretation propagates everywhere record decoding needs time or ID fields.
