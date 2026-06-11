# Research: sources/perfetto/src/bigtrace/worker/repository_policies/gcs_trace_processor_loader.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/gcs_trace_processor_loader.h`
- Purpose: declaration of the GCS-backed trace loader.
- Important symbols/config: `GcsTraceProcessorLoader` overrides `LoadTraceProcessor`.
- Dependencies/integration: plugs into `WorkerImpl` registry under the `/gcs` prefix.
- Risks/study notes: interface surface is intentionally narrow; all policy details live in the `.cc`.
