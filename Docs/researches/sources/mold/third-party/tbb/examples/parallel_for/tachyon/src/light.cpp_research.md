# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.cpp`
Implements point lights as intersectable spheres. `newlight()` allocates a `point_light`; `light_intersect()` ignores shadow rays and otherwise solves the sphere hit; `light_normal()` returns the outward sphere normal, flipped if needed. Depends on generic object dispatch and vector math. Risk: lights are treated as unbounded for bbox purposes, so acceleration structures cannot contain them based on bounds.
