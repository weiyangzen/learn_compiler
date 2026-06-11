# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/render.cpp`
Top-level scene renderer. `renderscene()` optionally enables grid acceleration with `engrid_scene(&rootobj)` when `scene.boundmode` is enabled, then calls `trace_region()` over the full image; older TGA file output scaffolding is commented out. Depends on tracing, UI/video, global object list, and grid acceleration. Study note: the actual pixel loop is delegated completely to `trace_region()` in unseen code.
