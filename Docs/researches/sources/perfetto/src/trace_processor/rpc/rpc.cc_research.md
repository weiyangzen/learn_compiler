# Research: sources/perfetto/src/trace_processor/rpc/rpc.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/rpc.cc`
Purpose: implements the trace-processor RPC protocol, request demux, streaming responses, legacy endpoint helpers, metatrace, summarizers, and reset/status operations. Important symbols are the local `Response` wrapper over `TraceProcessorRpcStream`, `Rpc::OnRpcRequest`, `ParseRpcRequest`, sequence-id enforcement, `Parse`, `NotifyEndOfFile`, `Query`, `ComputeMetricInternal`, `ComputeTraceSummaryInternal`, `ResetTraceProcessor`, and summarizer CRUD branches. Dependencies span `TraceProcessor`, query-result serialization, proto ring buffering, metatrace, metrics/summary protos, and time/progress utilities. Risks/study: framing or sequence errors cause fatal channel closure, progress logging goes to stderr, query streaming handles oversize result batches by replacing them with an error response, and parser state intentionally survives RPC-session resets except for the owned `TraceProcessor`.
