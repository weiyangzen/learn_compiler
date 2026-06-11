# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation.cc`
Purpose: computes per-view visibility from hierarchical order plus local dimensions. Important symbols are `IS_VISIBLE = 0`, `VisibilityComputation::Compute`, `computed_visibility`, and `visibility_flag_set`; the algorithm propagates only the parent’s visibility flag, then separately applies `width() > 0 && height() > 0` for the final visible bit. Dependencies are the DFS/top-down ordering from `viewcapture_views_extractor` and pbzero `ViewDecoder` accessors. Risks/study: semantics intentionally allow a child of a zero-size parent to remain visible if the parent’s visibility flag is set; incorrect input order would break propagation.
