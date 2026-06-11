# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_svg.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_svg.sql`
Purpose: converts traces into interactive SVG timelines with slices, thread states, and counters.

Important symbols/configuration: utility functions handle XML escaping, duration/number formatting, geometry scaling, colors, and SVG element generation. `_intervals_to_positions` is the core geometry macro, adding group metadata and counter scaling. `_svg_from_positions*`, `_generate_tracks_by_group*`, and `_combine_track_svgs` build labeled/unlabeled tracks and full SVG documents. `_svg_timeline` and `_svg_timeline_with_counters` are the main convenience macros.

Dependencies: many Perfetto SQL macro features, window/group functions, optional `href`, and expected input schemas for slice/thread-state/counter tables.

Integration role: a reusable rendering pipeline for emitting trace subsets as standalone SVG artifacts.

Risks/study notes: substantial string concatenation/query nesting may be expensive on large traces; several calculations guard against counter divide-by-zero, but label/layout assumptions are still heuristic; width cutoffs can silently drop very short intervals.
