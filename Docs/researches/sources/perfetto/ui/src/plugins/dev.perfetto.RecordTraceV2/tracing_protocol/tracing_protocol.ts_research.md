# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/tracing_protocol.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/tracing_protocol/tracing_protocol.ts`
Purpose: implements the consumer side of Perfetto’s IPC socket protocol, including service binding, unary RPCs, streaming RPCs, and frame parsing. Important symbols: `TracingProtocol`, static `create()`, `invoke()`, `invokeStreaming()`, `PacketStream`, `ServiceStateMerger`, `RPC_METHODS`, and `RPC_STREAMING_METHODS`. Dependencies/integration: sits on top of a generic `ByteStream`, uses protobuf encoders/decoders, `ProtoRingBuffer`, `PacketAssembler`, and drives higher-level tracing/session code. Risks/study notes: `close()` clears pending invokes without rejecting waiting callers; `parseFrame()` throws on failed RPCs/unknown frames, so callers must rely on outer error boundaries; `Flush` is marked `failSilently` because the protocol may omit a normal success path.
