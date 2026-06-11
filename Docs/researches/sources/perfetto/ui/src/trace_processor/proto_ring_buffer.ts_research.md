# Research: sources/perfetto/ui/src/trace_processor/proto_ring_buffer.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/proto_ring_buffer.ts`
- Purpose: Incrementally tokenizes framed protobuf or fixed-size message streams with a ring buffer and fast path for already-atomic messages.
- Important symbols/config: `ProtoRingBuffer`, `ProtoTokenizationMode`, `kGrowBytes = 128 * 1024`, `kMaxMsgSize = 1 GiB`; methods `append`, `readMessage`, `tryReadMessage`.
- Dependencies/integration/risk: Used by RPC and likely binary stream consumers; correctness depends on framing assumptions. Important risk points are one-byte protobuf tag assumption in `PROTO_PREAMBLE` mode and memory growth/retention behavior when callers hold returned buffers.
