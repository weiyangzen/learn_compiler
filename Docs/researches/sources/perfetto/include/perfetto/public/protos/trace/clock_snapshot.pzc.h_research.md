# Research: sources/perfetto/include/perfetto/public/protos/trace/clock_snapshot.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/trace/clock_snapshot.pzc.h`
- Purpose: generated trace payload definitions for clock snapshots.
- Key symbols: `perfetto_protos_ClockSnapshot`, nested `Clock`, nested enum `BuiltinClocks`, fields `clock_id`, `timestamp`, `is_incremental`, `unit_multiplier_ns`, `primary_trace_clock`.
- Dependencies/integration: referenced from trace packets elsewhere; ties trace timestamps to explicit clock domains.
- Risks/study notes: contains both generic `clock_id` and built-in-clock enum usages, so readers need to handle named and numeric clock identity.
