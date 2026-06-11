# Research: sources/perfetto/protos/perfetto/trace_processor/trace_processor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/trace_processor.proto`
Purpose: defines the RPC wire protocol and argument/result schemas for trace-processor HTTP/WASM/binary interfaces. Important symbols: `TraceProcessorApiVersion`, `TraceProcessorRpcStream`, `TraceProcessorRpc` with request/response method enum, `QueryArgs/Result`, metric, metatrace, status, reset, SQL package registration, trace summary, summarizer lifecycle messages, and many result wrappers. Dependencies: imports `descriptor.proto`, `metatrace_categories.proto`, and trace-summary file schema. Integration role: this is the public-ish ABI for non-C++ trace-processor integrations. Risks/study: method IDs and message-field allocations are compatibility-sensitive; several reserved IDs document protocol evolution.
