# Research: sources/perfetto/protos/perfetto/trace_processor/proto_files.gni

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/proto_files.gni`
Purpose: shared GN variable enumerating trace-processor proto base names. Important config: `trace_processor_protos = ["metatrace_categories", "serialization", "stack", "trace_processor"]`. Integration role: reused by multiple BUILD files for consistent codegen sets. Risks/study: adding/removing entries changes both C++ and UI-side generated proto coverage.
