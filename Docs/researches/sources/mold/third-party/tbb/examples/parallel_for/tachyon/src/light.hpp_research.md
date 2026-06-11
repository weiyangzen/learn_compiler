# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/light.hpp`
Defines `point_light` and declares `newlight()`, with private bbox/intersect/normal when `LIGHT_PRIVATE` is set. Integration role is both scene light source and visible emissive object. Study note: emissive behavior comes from `tex->islight`, not from the struct itself.
