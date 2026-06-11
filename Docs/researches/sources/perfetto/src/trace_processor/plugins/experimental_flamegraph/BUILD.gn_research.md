# Research: sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flamegraph/BUILD.gn`
Builds the flamegraph plugin and its helper algorithms under SQLite TP support. Dependencies bring in profiler/importer/storage/table layers, consistent with constructing flamegraph trees from heap graphs, heap profiles, and perf samples.
