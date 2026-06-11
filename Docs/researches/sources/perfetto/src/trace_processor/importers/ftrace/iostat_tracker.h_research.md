# Research: sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/iostat_tracker.h`
- Purpose: declares the F2FS iostat parser entry points.
- Important symbols: `ParseF2fsIostat` and `ParseF2fsIostatLatency`; context is immutable after construction.
- Dependencies/integration: minimal wrapper over `TraceProcessorContext`.
- Risks/study notes: all naming/unit choices are embedded in implementation; header gives no abstraction beyond event dispatch.
