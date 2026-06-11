# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/flamegraph.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/flamegraph.sql`
- Purpose: macro toolkit for flamegraph filtering, aggregation, hashing, grouping, and layout. Key symbols: `_viz_flamegraph_prepare_filter`, `_viz_flamegraph_filter_frames`, `_viz_flamegraph_accumulate`, `_viz_flamegraph_*_hash`, `_viz_flamegraph_merge_hashes`, local/global layout macros; deps on `graphs.scan` and `std.metasql.unparenthesize`. Integration: substantial SQL metaprogramming backbone for flamegraph UI generation. Risks/study notes: file is case-sensitive and intentionally formatter-disabled; complexity is high, so grouping/hash semantics are the main study target.
