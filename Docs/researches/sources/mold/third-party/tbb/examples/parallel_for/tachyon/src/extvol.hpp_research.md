# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.hpp`
Defines the `extvol` object and declares `newextvol()` plus `ext_volume_texture()`. Important fields are bounds, ambient/diffuse/opacity, sample count, and evaluator callback. Integration role is bridging analytic scene objects with procedural scalar volumes. Study note: it embeds a normal `texture *tex`, so volume objects still participate in generic shading paths.
