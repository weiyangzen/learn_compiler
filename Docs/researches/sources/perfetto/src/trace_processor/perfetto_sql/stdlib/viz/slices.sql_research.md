# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/slices.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/slices.sql`
- Purpose: slice aggregation helpers for UI. Symbols: `_viz_slice_ancestor_agg` performs upward aggregation through slice trees; `_viz_slices_for_ui_table` unions contextual thread/process slices with all remaining slice tracks. Integration: creates a “UI-friendly” slice universe. Risk: the union intentionally broadens beyond thread/process tracks, so callers may see heterogeneous track semantics.
