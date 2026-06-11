# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/box.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/box.cpp`
Axis-aligned box primitive implementation. `newbox()` installs `box_methods`; `box_intersect()` performs slab intersection and records entry/exit `t`; `box_normal()` approximates face normal by selecting the largest absolute offset from center. Depends on `add_intersection`, vector math, and `rt_getmem`. Risk: ties in `box_normal()` can produce ambiguous normals on edges/corners, and both entry and exit hits are always emitted.
