# Research: sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.cc`
- Purpose: loads a local trace file into a new `TraceProcessor`.
- Important symbols/config: `LoadTraceProcessor()` creates a default `trace_processor::Config`, then delegates actual loading to `trace_processor::ReadTrace`.
- Dependencies/integration: simplest `TraceProcessorLoader` implementation; used for `/local` worker prefix.
- Risks/study notes: inherits whatever path handling and validation `WorkerImpl` and `ReadTrace` provide; no extra sandboxing is visible here.
