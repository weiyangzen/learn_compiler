# Research: sources/perfetto/src/bigtrace/worker/worker_impl.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/worker_impl.h`
- Purpose: declaration of the worker gRPC service and its loader registry.
- Important symbols/config: constructor takes `unordered_map<std::string, std::unique_ptr<TraceProcessorLoader>> registry`.
- Dependencies/integration: derives from generated `protos::BigtraceWorker::Service`.
- Risks/study notes: registry ownership is exclusive to the worker instance; prefixes are part of the worker’s external API contract.
