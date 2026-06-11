# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/quadric.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/quadric.cpp`
Generic quadric-surface primitive. `newquadric()` allocates a zero-centered surface; `quadric_intersect()` solves the quadratic form against a normalized ray; `quadric_normal()` computes the gradient of the implicit equation and flips it toward the viewer. Depends on `quadmatrix`, vector helpers, and hit insertion. Risks: bbox is always unbounded, linear case divides by `Bq` without zero guard, and no constructor in the visible API sets matrix coefficients or texture.
