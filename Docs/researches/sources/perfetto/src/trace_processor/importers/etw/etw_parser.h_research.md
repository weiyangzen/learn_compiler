# Research: sources/perfetto/src/trace_processor/importers/etw/etw_parser.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/etw_parser.h`
Purpose: declaration of the ETW parser plus its helper methods for specific event kinds and task/wait state mapping. State includes `SchedEventState`, an anonymized-process string ID, and a `DiskIoTracker`.
Integration: used solely by `EtwModuleImpl` in the visible code. Study note: `FileIoTracker` is not stored as a member here because it is accessed through `TraceProcessorContext`.
