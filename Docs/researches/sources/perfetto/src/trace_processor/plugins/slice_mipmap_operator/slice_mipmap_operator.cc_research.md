# Research: sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator.cc`
Implements create-only SQLite virtual table module `__intrinsic_slice_mipmap`. `Create` executes an input SQL source table, groups rows by `depth`, and builds per-depth `ImplicitSegmentForest<Slice, Agg>` plus timestamp/id arrays; `FilterImpl` answers `(window_start, window_end, window_step)` queries by batching lower-bound searches with `GallopingSearch` and querying the segment forest to emit one representative slice per depth/window bucket. Dependencies include `ImplicitSegmentForest`, module state manager, SQL execution helpers, galloping search, and SQLite module APIs. Integration role: backend acceleration for UI-friendly coarse rendering of dense slice tracks. Risks/study notes: `Create` assumes source columns are ordered as `id, ts, dur, depth`; results are appended unsorted across depths, so callers should not assume global ordering unless enforced elsewhere.
