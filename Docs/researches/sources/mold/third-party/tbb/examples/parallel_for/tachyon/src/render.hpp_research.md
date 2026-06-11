# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.hpp`
Minimal declaration header for `renderscene(scenedef)`. Integration role is the bridge from scene setup to tracing execution. Study note: it passes `scenedef` by value, so scene-wide mutations inside `renderscene()` do not propagate back.
