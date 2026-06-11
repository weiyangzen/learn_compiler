# Research: sources/perfetto/src/trace_processor/core/util/sort_benchmark.cc

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/core/util/sort_benchmark.cc`
- Purpose: microbenchmarks comparing custom radix sorts against standard library sorts for fixed-width numeric keys and string keys.
- Important symbols: `PodObject`, `StringPtr`, tag-dispatched `LsdSorter<>`/`MsdSorter<>`, `BM_DataframeSortLsd`, `BM_DataframeSortMsd`, and `IsBenchmarkFunctionalOnly()` gated by `BENCHMARK_FUNCTIONAL_TEST_ONLY`.
- Dependencies: Google Benchmark, `<random>`, and `sort.h`. `StringPtr` is deliberately trivially copyable so it can be fed to `MsdRadixSort`.
- Integration role: provides perf evidence for adopting/custom-tuning `sort.h`; benchmark sizes scale from tiny functional runs to multi-million-element runs.
- Risks: `LsdSorter<RadixSortTag>` passes `reinterpret_cast` of native `uint64_t` keys without endian conversion, while `sort.h` documents big-endian expectations for multi-byte keys; benchmark results may reflect host-endian behavior rather than the documented contract. The MSD baseline uses `std::sort`, not `std::stable_sort`, so stability tradeoffs are not compared there.
- Study notes: benchmarks rebuild a working copy each iteration, so they mostly measure sort cost rather than input generation cost.
