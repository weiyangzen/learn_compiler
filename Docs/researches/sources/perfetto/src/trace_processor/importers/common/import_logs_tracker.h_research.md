# Research: sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.h`
Defines the logging contract and intended taxonomy for import failures. Important API detail: `RecordAnalysisError` requires contextual args because it has neither timestamp nor byte offset, and there is a convenience overload for `size_t` byte offsets. Dependencies are light at the header level (`ArgsTracker`, `TraceFileTable::Id`); integration role is standardizing importer error reporting across phases. Study note: the comments are normative guidance, not enforced policy.
