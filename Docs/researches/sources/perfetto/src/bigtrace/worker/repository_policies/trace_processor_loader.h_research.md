# Research: sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.h`
- Purpose: abstract interface for loading traces from different backends into `TraceProcessor` instances.
- Important symbols/config: pure virtual `LoadTraceProcessor(const std::string& path)`.
- Dependencies/integration: worker dispatches on path prefix to a registered `TraceProcessorLoader`.
- Risks/study notes: contract returns a fully loaded processor, so implementations own both transport and ingestion concerns.
