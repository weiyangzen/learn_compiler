# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/objbound.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/objbound.cpp`
Older octree-like bounding-box subdivision path. `dividespace()` computes a global bound then `octreespace()` recursively partitions children into eight `bndbox` regions when object counts exceed a threshold, using `objinside()` and list surgery via `movenextobj()`. Depends on `bndbox`, bbox-capable objects, and shared object list layout. Risks: it assumes bbox results for all objects in `globalbound()`, leaves skipped objects at higher levels, and appears superseded by grid acceleration in `render.cpp`.
