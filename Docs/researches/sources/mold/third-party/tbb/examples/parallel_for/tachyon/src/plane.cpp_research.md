# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/plane.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/plane.cpp`
Infinite plane primitive. `newplane()` stores normalized normal and plane constant `d`; `plane_intersect()` solves ray-plane `t`; `plane_normal()` returns the stored normal unchanged. Depends on vector helpers and generic hit insertion. Risk: plane is single equation only, so texture orientation and finite clipping must come from higher layers.
