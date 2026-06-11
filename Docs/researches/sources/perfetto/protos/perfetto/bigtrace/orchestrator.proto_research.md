# Research: sources/perfetto/protos/perfetto/bigtrace/orchestrator.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/bigtrace/orchestrator.proto`
- Purpose: proto3/gRPC contract for the Bigtrace orchestrator service.
- Important symbols: `service BigtraceOrchestrator` with streaming `Query(BigtraceQueryArgs) returns (stream BigtraceQueryResponse)`; args include `repeated string traces` and optional SQL; response carries optional `trace` plus repeated `QueryResult`.
- Dependencies: imports `trace_processor.proto` for `QueryResult`.
- Integration role: front-door RPC for fan-out querying across multiple traces/workers.
- Risks: `optional` in proto3 requires modern codegen/runtime support; returned `QueryResult` chunks are per-trace but ordering/aggregation semantics live outside this schema.
- Study notes: the stream is at the response-message level, not individual `QueryResult` rows.
