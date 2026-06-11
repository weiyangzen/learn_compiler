# Research: sources/perfetto/ui/src/trace_processor/engine.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/engine.ts`
- Purpose: Core trace-processor RPC abstraction: engine interface, base request/response state machine, query streaming, metrics, metatrace, summarizer APIs, and tagged `EngineProxy`.
- Important symbols/config: `Engine`/`EngineBase`/`EngineProxy`; pending request queues per RPC kind; protobuf decode bypass for `TPM_QUERY_STREAMING`; query log ring (`QUERY_LOG_BUFFER_SIZE = 1024`); `TraceProcessorConfig`.
- Dependencies/integration/risk: Central integration point for protobuf RPC (`protos`), `ProtoRingBuffer`, and `QueryResult`. High-risk areas are sequence handling, mutable override of `protos.QueryResult.decode`, strict single-flight behavior for some RPCs, and `EngineProxy.computeMetric` returning a never-resolving promise when disposed.
