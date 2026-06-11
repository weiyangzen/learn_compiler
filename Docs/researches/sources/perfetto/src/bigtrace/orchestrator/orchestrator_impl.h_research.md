# Research: sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.h

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.h`
- Purpose: declaration of the orchestrator gRPC service class and concurrency limit defaults.
- Important symbols/config: unnamed-namespace `kDefaultMaxQueryConcurrency = 8`; members include worker `stub_`, `max_query_concurrency_`, `query_count_`, and `query_count_mutex_`.
- Dependencies/integration: derives from generated `protos::BigtraceOrchestrator::Service`; includes worker/orchestrator grpc headers and `thread_pool.h`.
- Risks/study notes: `pool_` is declared but unused in the visible implementation, suggesting dead state or an incomplete refactor.
