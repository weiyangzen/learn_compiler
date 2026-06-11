# Research: sources/perfetto/src/bigtrace/worker/worker_impl.cc

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/worker/worker_impl.cc`
- Purpose: gRPC worker service that validates a trace URI prefix, loads the trace, executes a SQL query, and returns serialized query results.
- Important symbols/config: `WorkerImpl::QueryTrace`; registry-based prefix dispatch (`/gcs`, `/local`); result serialization via `trace_processor::QueryResultSerializer`.
- Dependencies/integration: depends on trace loaders, trace processor query API, and generated worker protos.
- Risks/study notes: cancellation path is subtle and likely flawed in the visible code: it loops on `!execute_query_thread.joinable()` even though a started `std::thread` is joinable immediately, so the intended repeated `InterruptQuery()` behavior may not run as described. The main loop also busy-checks `IsCancelled()`/`is_thread_done` without sleeping when the query is running.
