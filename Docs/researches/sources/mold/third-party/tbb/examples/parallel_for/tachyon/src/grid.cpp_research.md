# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.cpp`
Implements uniform-grid spatial subdivision and traversal. `engrid_scene()` wraps sufficiently large bounded-object lists into a top-level grid, `engrid_object()` inserts objects into every covered voxel, `engrid_cell()` can recursively replace dense cells with subgrids, and `grid_intersect()` performs 3D DDA traversal with per-ray mailboxing via `ry->mbox` and `serial`. Depends on bbox support for objects, object IDs, vector math, and global `silent_mode`. Risks: `grid_free()` appears to loop incorrectly without advancing `lcur`, index bounds checks use `>` rather than `>=`, unbounded objects stay outside the grid, and ownership/lifetime is subtle.
