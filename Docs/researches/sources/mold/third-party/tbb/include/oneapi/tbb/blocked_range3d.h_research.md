# Research: sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range3d.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range3d.h`
- Purpose: 3D counterpart to `blocked_range2d`, modeling page/row/column iteration spaces.
- Important symbols: `blocked_range3d<PageValue, RowValue, ColValue>`; accessors `pages()`, `rows()`, `cols()`; `do_split` chooses one dimension to divide.
- Dependencies: `blocked_range.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: enables hierarchical partitioning of volumetric or tensor-like loops in TBB algorithms.
- Risks: split heuristic is pairwise and approximate, not globally optimal; older copyright/update range suggests this header is comparatively stable/legacy.
- Study notes: `do_split` compares normalized sizes across dimensions and updates the chosen dimension’s private `my_begin` directly.
