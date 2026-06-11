# Research: sources/perfetto/src/base/flat_hash_map_benchmark.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/flat_hash_map_benchmark.cc`
- Purpose: comprehensive benchmark harness comparing Perfetto flat hash maps against STL and optional third-party hash maps under many workloads.
- Important symbols/config: STL-compat wrappers `Ours` and `OursV2`; many benchmark families for inserts/lookups/collisions/duplicates/heterogeneous lookup/erase/tombstones; optional `PERFETTO_HASH_MAP_COMPARE_ABSL` and `PERFETTO_HASH_MAP_COMPARE_THIRD_PARTY_LIBS`; external datasets from `/tmp/trace_strings` and `/tmp/tids`.
- Dependencies/integration/risks/study notes: depends on Google Benchmark and optional Abseil/Folly/Tessil. Results are sensitive to wrapper overhead, environment variables, external data availability, and build flags, so this is benchmarking infrastructure rather than production logic.
