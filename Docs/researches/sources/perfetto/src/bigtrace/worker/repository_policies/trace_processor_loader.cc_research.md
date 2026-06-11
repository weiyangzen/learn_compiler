# Research: sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.cc`
- Purpose: out-of-line virtual destructor definition for the loader interface.
- Important symbols/config: `TraceProcessorLoader::~TraceProcessorLoader() = default;`.
- Dependencies/integration: anchors vtable for policy subclasses.
- Risks/study notes: minimal, ABI-only role.
