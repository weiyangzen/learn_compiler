# Research: sources/perfetto/src/traceconv/trace_to_firefox.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_firefox.cc`
- Purpose: exports a loaded trace as Firefox Profiler JSON/blob output using a trace-processor SQL module.
- Important symbols: `TraceToFirefoxProfile`, `LoadTrace`, and SQL `INCLUDE PERFETTO MODULE export.to_firefox_profile; SELECT CAST(export_to_firefox_profile() AS BLOB);`.
- Risk/study notes: error reporting is coarse (`false` on load failure, `CHECK` on export assumptions); this path is thin glue over trace-processor SQL functionality.
