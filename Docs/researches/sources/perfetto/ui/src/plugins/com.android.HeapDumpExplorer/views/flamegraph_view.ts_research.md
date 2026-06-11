# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/flamegraph_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/flamegraph_view.ts`
Purpose: wraps Perfetto flamegraph panel for heap class-tree metrics and injects an action to open selected-node objects in HDE tabs. Important symbols: exported metric names `METRIC_OBJECT_SIZE` and `METRIC_DOMINATED_OBJECT_SIZE`, `UNAGG_PROPS`, `SELF_COUNT_AGG_PROP`, `buildMetric`, `METRIC_SPECS`, `buildHeapGraphMetrics`, default-state initialization with `Flamegraph.createDefaultState`. Dependencies: `FlamegraphPanel`, flamegraph widget types/state, trace object, stdlib heap class-tree modules. Integration role: central visualization entry for class-tree and dominator-tree aggregations, with pivot support from object detail/session state. Risks/study notes: `path_hash_stable` must remain an unaggregatable text property for pivoting to work; metrics are cached per `upid:ts`, so dump identity drives refresh.
