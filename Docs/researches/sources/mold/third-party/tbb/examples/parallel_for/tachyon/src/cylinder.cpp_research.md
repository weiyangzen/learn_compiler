# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/cylinder.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/cylinder.cpp`
Implements infinite and finite cylinders via shared `cylinder` storage plus two method tables. `newcylinder()`/`newfcylinder()` choose `cylinder_intersect()` vs `fcylinder_intersect()`; `cylinder_normal()` projects the hit to the axis and flips normal for double-sided shading; finite bbox derives from endpoints plus radius. Depends on vector macros, `add_intersection`, and `rt_getmem`. Risks: the infinite-cylinder parallel-ray branch computes `tin/tout` but never adds intersections, finite-cylinder end caps are absent, and several calculations rely on normalized/unnormalized axis mixes.
