# Research: sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.h`
- Purpose: declaration of the local-filesystem trace loader.
- Important symbols/config: single `LoadTraceProcessor` override.
- Dependencies/integration: plugs into worker registry.
- Risks/study notes: low complexity; local path semantics are enforced by caller.
