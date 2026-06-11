# Research: sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/gpu_work_period_tracker.h`
- Purpose: small tracker interface for GPU work-period event parsing.
- Important symbols: only public API is `ParseGpuWorkPeriodEvent`; cached `StringId`s exist solely for import-log argument keys.
- Dependencies/integration: requires `TraceProcessorContext` and `protozero::ConstBytes`.
- Risks/study notes: no visible state reset or validation helpers; all semantics live in the `.cc`.
