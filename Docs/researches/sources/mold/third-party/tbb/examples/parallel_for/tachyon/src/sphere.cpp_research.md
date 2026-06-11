# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/sphere.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/sphere.cpp`
Sphere primitive implementation. `newsphere()` allocates the object; `sphere_bbox()` returns tight bounds; `sphere_intersect()` solves the standard sphere quadratic in a projection form; `sphere_normal()` returns outward normal flipped if backfacing. Depends on hit insertion and vector math. Integration role is foundational primitive used directly and as a building block in `rt_polycylinder()`. Risk: both intersections are appended unsorted and numeric thresholds rely on `SPEPSILON`.
