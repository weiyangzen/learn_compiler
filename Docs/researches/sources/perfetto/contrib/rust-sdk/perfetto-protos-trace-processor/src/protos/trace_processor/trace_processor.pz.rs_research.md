# Research: sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_processor/trace_processor.pz.rs

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_processor/trace_processor.pz.rs`
Core generated RPC schema for trace processor communication. It defines API versions, query result cell typing, summarizer RPCs, trace summary requests/results, metric computation, reset/register/status/query messages, and the `TraceProcessorRpc` envelope/stream. This file is the key ABI contract for any typed client; risks are compatibility breaks when server API versions move faster than the generated bindings.
