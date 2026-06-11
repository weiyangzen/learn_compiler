# Research: sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_details_panel.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.HeapProfile/heap_profile_details_panel.ts`
- Purpose: flamegraph-based details panel for heap-profile events and area selections, including heap-dump explorer actions and pprof download for supported profile types.
- Important symbols:
  `HeapProfileFlamegraphDetailsPanel`;
  `flamegraphMetrics`, `flamegraphMetricsForHeapProfile`;
  `downloadPprof`;
  optional-action builders for heap-graph views.
- Dependencies: large stack of flamegraph/query-flamegraph widgets, extensions API, trace converter, modal UI, TP SQL modules for heap-profile and heap-graph trees.
- Integration role: the main analysis surface for heap profile tracks and selections, parameterized by `ProfileDescriptor`.
- Risks:
  SQL is heavily string-interpolated with `upid`, `ts`, `tsEnd`, `heapName`.
  serialization migration is transitional and explicitly slated for later removal.
  Java heap-graph optional actions depend on another plugin (`com.android.HeapDumpExplorer`) being enabled.
- Study notes: native/generic/java-sample profiles use callstack aggregation over `heap_profile_allocation`; Java heap graphs expose four metrics (object/dominated size/count) and can materialize duplicate-object views for SQL-table tabs.
