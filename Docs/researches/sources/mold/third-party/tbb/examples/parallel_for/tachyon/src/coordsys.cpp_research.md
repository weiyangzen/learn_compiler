# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/coordsys.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/coordsys.cpp`
Texture-coordinate conversion helpers. `xytopolar()`, `xyztocyl()`, and `xyztospr()` map Cartesian points into polar/cylindrical/spherical `u,v`. Depends only on `sqrt`, `acos`, `TWOPI`, and `vector`. Risks: division by zero is possible at the origin or poles, and the formulas encode specific axis/orientation choices that texture code must match.
