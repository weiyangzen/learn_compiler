# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/extvol.cpp`
Volume-rendering support wrapped as a box-like object with custom texture evaluation. `newextvol()` clones selected material fields into an internal `texture` whose `texfunc` is `ext_volume_texture()`; that function ray-marches between box entry/exit, accumulates color/opacities, estimates gradients for diffuse lighting, and falls back to `shade_transmission()`. Depends on `box_intersect`, `box_normal`, global light state, and an external scalar `evaluator`. Risks: repeated slab code, gradient samples can go outside `[0,1]`, no shadowing for volume lighting, and `tex->obj` is used as a type-punned backpointer.
