# Research: sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.cc`
Implements nested trace-file bookkeeping in `TraceFileTable` plus early metadata emission for non-container traces. `AddFileImpl` records parent-child relationships using `parsing_stack_`, `StartParsing` sets trace type, processing order, and container flag, and `DoneParsing` finalizes size and logs `trace_size_bytes` for non-container files. Dependencies include `GlobalMetadataTracker`, trace-type utilities, and storage tables. Risks: correct parentage depends on balanced `StartParsing`/`DoneParsing`, and container classification is hardcoded via `IsContainerTraceType`.
