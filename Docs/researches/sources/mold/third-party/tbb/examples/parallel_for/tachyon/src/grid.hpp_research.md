# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/grid.hpp`
Declares grid acceleration APIs and, under `GRID_PRIVATE`, the `objectlist`, `grid`, and `gridindex` structs plus voxel conversion macros. Integration role is the internal data model for `render.cpp` acceleration. Study note: grids participate in the same `object_methods` dispatch as ordinary primitives.
