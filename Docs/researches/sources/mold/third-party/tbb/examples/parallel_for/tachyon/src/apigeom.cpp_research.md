# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apigeom.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apigeom.cpp`
Implements higher-level geometry helpers on top of primitive API calls. `rt_polycylinder()` expands polylines into spheres plus finite cylinders; `rt_heightfield()` and private `rt_sheightfield()` triangulate scalar grids; `rt_landscape()` builds fractal terrain with `subdivide()`/`adjust()`. Depends on `rt_sphere`, `rt_fcylinder`, `rt_tri`, `rt_stri`, vector math, `malloc/free`, and `rand`. Risks: no allocation checks, boundary normals are forced upward, procedural terrain is deterministic from `srand(m*n)`, and heightfield indexing assumes valid `m`,`n`,`field`.
