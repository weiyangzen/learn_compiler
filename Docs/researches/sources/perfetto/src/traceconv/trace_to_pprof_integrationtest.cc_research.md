# Research: sources/perfetto/src/traceconv/trace_to_pprof_integrationtest.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_pprof_integrationtest.cc`
- Purpose: end-to-end tests for `TraceToProfile` output, using `PprofProfileReader` to validate resulting pprof structure and values.
- Coverage: auto-detects profile mode, Java heap graph naming/tree shape, huge allocation sizes, explicit output directory creation, native heap/perf sample conversions, and one large real-trace Java heap graph case.
- Risk/study notes: helper assumes each test input yields exactly one profile file; good reference for expected sample names, annotation behavior, and value semantics.
