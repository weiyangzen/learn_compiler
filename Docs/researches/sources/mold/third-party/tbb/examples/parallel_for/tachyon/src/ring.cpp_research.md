# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ring.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ring.cpp`
Annulus primitive implemented as a plane hit plus radial test. `newring()` stores center/normal/radii; `ring_bbox()` uses a simple sphere-like AABB of `outrad`; `ring_intersect()` computes plane hit and accepts only if distance from center is between inner and outer radii; `ring_normal()` flips toward the incident ray. Depends on vector macros and hit insertion. Risk: bbox ignores plane orientation and can be very loose.
