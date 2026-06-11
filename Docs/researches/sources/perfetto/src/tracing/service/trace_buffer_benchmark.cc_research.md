# Research: sources/perfetto/src/tracing/service/trace_buffer_benchmark.cc

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_benchmark.cc`
- Purpose: benchmarks write/read performance for `TraceBufferV1` and `TraceBufferV2`.
- Important symbols: `GenerateChunkTemplates()` prebuilds fake chunk payloads; `BM_TraceBuffer_WR_SingleWriter`, `BM_TraceBuffer_WR_MultipleWriters`, and `BM_TraceBuffer_RD`; `BmArgs()` supports functional-only mode via `BENCHMARK_FUNCTIONAL_TEST_ONLY`.
- Dependencies/integration: uses `FakePacketFragment`, `TraceBufferV1`, `TraceBufferV2`, `ClientIdentity`, and `TracePacket` reads.
- Risks/study notes: read benchmark repopulates buffer inside each iteration because reads consume state; bytes processed use nominal chunk size, not exact serialized payload, so compare trends more than absolute byte fidelity.
