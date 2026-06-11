# Research: sources/perfetto/python/perfetto/bigtrace/api.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/bigtrace/api.py`
Purpose: client wrapper for querying a remote Bigtrace orchestrator over gRPC and flattening results into pandas.

Important symbols/configuration: `Bigtrace` sets max gRPC message sizes, builds `BigtraceOrchestratorStub`, and exposes `query(traces, sql_query)`. Each streamed `BigtraceQueryResponse` is converted via `QueryResultIterator`, and a `_trace_address` column is inserted.

Dependencies/integration: depends on generated orchestrator proto/grpc modules, pandas, `grpc`, and shared `PerfettoException`.

Risks/study notes: assumes each response has at least one `result` entry (`results[0].column_names`), so empty per-trace result streams would fail. Errors are wrapped only for `grpc.RpcError`; local data-shape issues propagate directly.
