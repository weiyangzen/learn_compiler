# Research: sources/perfetto/gn/perfetto_benchmarks.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_benchmarks.gni`
Static list of benchmark targets, extended conditionally when heap profiling is enabled. It acts as a manifest for benchmark aggregation rather than logic. Study note: changes here affect what higher-level “build all benchmarks” targets include, so omissions are more likely than code bugs.
