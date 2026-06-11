# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apitrigeom.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/apitrigeom.cpp`
Builds triangle-tessellated approximations of analytic shapes for raster APIs or triangle-only paths. Key routines are `rt_tri_fcylinder()`, `rt_tri_ring()`, `rt_tri_box()`, and `rt_tri_plane()`; `rt_tri_cylinder()` currently delegates to analytic `rt_fcylinder()`, and `rt_tri_sphere()` is empty. Depends on vector macros/helpers and `rt_tri`/`rt_stri`. Risk: naming suggests pure triangulation, but cylinder/plane behavior is mixed and sphere tessellation is unimplemented.
