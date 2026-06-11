# Research: sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/experimental_slice_layout.cc`
Implements `experimental_slice_layout(track_id_csv)` by selecting slices on requested tracks, grouping each root “stalactite”, assigning non-overlapping `layout_depth`s, and caching results keyed by the raw filter string. Important symbols are `GroupInfo`, `InsertSlice`, `ComputeLayoutTable`, and the cache of `CachedRow`; risks are quadratic-ish worst-case layout search despite a fallback heuristic, cache misses for equivalent but differently ordered filter strings, and reliance on comma-separated string parsing instead of typed lists.
