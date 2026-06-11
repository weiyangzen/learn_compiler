# Research: sources/perfetto/src/tracing/service/packet_stream_validator_benchmark.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/packet_stream_validator_benchmark.cc`
- Purpose: microbenchmark for validator throughput on realistic fragmented ftrace-like packets.
- Important symbols: `BM_PacketStreamValidator` builds a `TracePacket` with ~64 `sched_switch` events, serializes it, duplicates it 10 times, splits into 512-byte slices, and repeatedly validates.
- Dependencies/integration: uses `benchmark`, `protozero::HeapBuffered`, generated ftrace/test protozero builders, and `Slice::Allocate`.
- Risks/study notes: benchmark isolates validator cost by prebuilding packet bytes outside the measurement loop.
