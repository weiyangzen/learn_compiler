# Research: sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.cc`
- Purpose: gRPC orchestrator service implementation that fans out one SQL query across many trace workers and streams aggregated per-trace responses back to the client.
- Important symbols/config: `ExecuteQueryOnTrace`, `ThreadRunLoop`, and `OrchestratorImpl::Query`; per-request concurrency is dynamically resized based on global active query count and `max_query_concurrency_`.
- Dependencies/integration: depends on worker gRPC stub, `ResizableTaskPool`, `TraceAddressPool`, `base::OnScopeExit`, and `base::SleepMicroseconds`.
- Risks/study notes: shared `grpc::Status`, shared response buffer, and query-count state are mutex-protected but cancellation/error propagation is coarse. Buffer draining intentionally batches writes to reduce `ServerWriter` contention. A worker error aborts the whole query.
