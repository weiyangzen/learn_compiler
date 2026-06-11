# Research: sources/perfetto/src/trace_processor/importers/archive/archive_entry.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/archive_entry.cc`
- Purpose: defines ordering for archive members before tokenization.
- Important symbols/config: `trace_priority` ranks proto traces first, container traces next, generic traces after that, and symbol traces last; ordering falls back to file `name` then archive `index`.
- Dependencies/integration: depends on `TraceType` and `IsContainerTraceType`; used as the `std::map` key in tar/zip readers.
- Risks/study notes: ordering policy is semantically important because proto traces may establish clock sync needed by later imports; symbol traces are deliberately postponed.
