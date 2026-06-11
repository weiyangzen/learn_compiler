# Research: sources/perfetto/src/protozero/test/protozero_benchmark.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/protozero_benchmark.cc`
Purpose: compares serialization throughput of libprotobuf, protozero, and a “speed-of-light” raw serializer.

- Important symbols: `SOLMsg`, `FillMessage_Simple`, `FillMessage_Nested`, `Clobber`, six `BM_Protozero_*` benchmarks, global 64 MiB cyclic buffer.
- Dependencies: Google Benchmark, `perfetto/protozero/static_buffer.h`, generated `pbzero` and official protobuf headers, `PERFETTO_ALWAYS_INLINE`, `unistd.h`.
- Integration role: quantifies serialization overhead and motivates protozero design tradeoffs.
- Risks: `SOLMsg` is intentionally unrealistic and unsafe outside benchmarking; `kBufPerIteration` must exceed actual write size. Results depend on CPU/memory behavior, and `Clobber` is explicitly compensating for out-of-order-store artifacts.
- Study notes: `StaticBuffered<pbzero::EveryField>` is the protozero baseline; nested benchmark includes recursive child emission to depth 3.
