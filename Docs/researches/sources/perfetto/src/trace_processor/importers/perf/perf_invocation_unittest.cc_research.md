# Research: sources/perfetto/src/trace_processor/importers/perf/perf_invocation_unittest.cc

Source group: `group-007511-1b2be5381232`
Grouped report: `Docs/researches/groups/group-007511-1b2be5381232_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/perf_invocation_unittest.cc`
Purpose: tests `PerfInvocation` builder validation and record-to-attr resolution. Important symbols: cases for empty builds, single-attr fallback, multi-attr offset validation, identifier vs ID lookup, and differing `sample_id_all` compatibility. Dependencies/integration: uses raw `perf_event_attr` payload layouts to validate the offset logic that `PerfDataTokenizer` depends on. Risks/study notes: the tests focus on attr selection and do not cover build IDs, cmdline propagation, or simpleperf-specific behavior.
