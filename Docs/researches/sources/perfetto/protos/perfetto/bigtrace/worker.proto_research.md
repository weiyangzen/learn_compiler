# Research: sources/perfetto/protos/perfetto/bigtrace/worker.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/bigtrace/worker.proto`
- Purpose: proto3/gRPC contract for individual Bigtrace workers.
- Important symbols: `service BigtraceWorker` with `QueryTrace(BigtraceQueryTraceArgs) returns (BigtraceQueryTraceResponse)`; request carries one trace path plus SQL; response carries optional `trace` and repeated `QueryResult`.
- Dependencies: imports `trace_processor.proto`.
- Integration role: per-trace execution backend underneath the orchestrator.
- Risks: comments describe a streaming response because results may be chunked, but the RPC signature is unary and encodes chunking inside repeated `QueryResult`; that mismatch is worth verifying when reading implementations.
- Study notes: schema shape mirrors orchestrator response but collapses fan-out to a single trace.
