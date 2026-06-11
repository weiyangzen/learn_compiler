# Research: sources/perfetto/include/perfetto/trace_processor/basic_types.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/basic_types.h`
Defines core public enums and structs for trace-processor configuration, SQL values, SQL package registration, and summary-spec wiring. Important symbols are `Config` with parsing/sorting/drop flags and runtime extension knobs, `SqlValue` tagged union, `SqlPackage`, `TraceSummaryComputationSpec`, `TraceSummaryOutputSpec`, `TraceSummarySpecBytes`, `StructuredQueryBytes`, and deprecated `SqlModule`. Dependencies are standard containers plus `perfetto/base/export.h` and `logging.h`; integration role is the stable type vocabulary used by `TraceProcessor` APIs. Risks/study notes: several config options are explicitly unstable/dev-only, `SqlValue` accessors enforce type via `PERFETTO_CHECK`, and the file shows both v1 metrics and newer summary/query extensibility coexisting.
