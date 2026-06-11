# Research: sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout_impl.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout_impl.h`
Defines the `ExperimentalSliceLayout` static table function interface that materializes an `experimental_slice_layout` table from `SliceTable` rows. Important symbols are `CachedRow { SliceId id; uint32_t layout_depth; }`, the nested `Cursor`, `ComputeLayoutTable`, and `InsertSlice`, plus a per-instance cache keyed by `StringPool::Id`, likely for argument-dependent memoization. Dependencies are Perfetto table-generation outputs (`tables_py.h`, `slice_tables_py.h`), `StaticTableFunction`, `DataframeSpec`, `TraceStorage`, and `StringPool`. Integration role: plugin-facing bridge between raw slices and a derived layout table for SQL consumption. Risk/study note: implementation details are absent here, so cache key semantics, argument parsing, and whether layout is stable across overlapping tracks must be inferred from tests only.
