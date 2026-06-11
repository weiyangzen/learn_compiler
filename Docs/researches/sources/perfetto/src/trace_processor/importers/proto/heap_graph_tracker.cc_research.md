# Research: sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/heap_graph_tracker.cc`
- Purpose: materializes Java heap graph dumps into Perfetto storage tables, resolves deferred type/field metadata, marks GC roots/reachability, computes shortest root paths, native sizes, and builds flamegraph rows.
- Key symbols: `ForReferenceSet`, `GetNormalizedType`/`NormalizeTypeName`/`DenormalizeTypeName`, `BuildSuperclassMap`, `PopulateNativeSize`, `PopulateSuperClasses`, `MarkRoot`, `UpdateShortestPaths`, `FindPathFromRoot`, `BuildFlamegraph`.
- Dependencies/integration: writes `HeapGraph*` tables plus `ExperimentalFlamegraphTable`; depends on `TraceStorage`, `GlobalStatsTracker`, heap graph proto enums, dataframe cursors, and helpers like `PackageFromLocation`.
- Risks/study notes: much logic is deferred until `FinalizeProfile`/`FinalizeAllProfiles`; truncated or malformed sequences increment stats instead of hard-failing; native-size attribution depends on exact `sun.misc.Cleaner`/`NativeAllocationRegistry` reference chains; weak/finalizer/phantom references intentionally suppress `referent` traversal.
