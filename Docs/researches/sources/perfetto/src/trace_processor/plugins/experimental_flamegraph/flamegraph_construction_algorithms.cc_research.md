# Research: sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/flamegraph_construction_algorithms.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/flamegraph_construction_algorithms.cc`
Contains the heavy lifting for building flamegraph trees: merging callsites by symbolized frame/mapping lineage, aggregating heap allocation metrics, and aggregating perf sampling counts with parent cumulative rollups. Key symbols are `MergedCallsite`, `BuildFlamegraphTableTreeStructure`, `BuildHeapProfileFlamegraph`, and `BuildNativeCallStackSamplingFlamegraph`; study notes include deliberate default timestamps on non-leaf rows, symbol-set expansion into multiple merged frames, and focus on cumulative parent propagation rather than exact temporal geometry.
