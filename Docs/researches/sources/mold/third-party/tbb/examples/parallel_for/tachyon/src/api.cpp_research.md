# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/api.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/api.cpp`
Purpose: C-style scene-construction API for the Tachyon renderer, adapted into the oneTBB example tree. Important symbols: `rt_initialize`, `rt_newscene`/`rt_deletescene`, camera/output/background/bounding/display setters, `apitextotex`, `rt_texture`, light/object creation helpers (`rt_box`, `rt_sphere`, `rt_tri`, `rt_extvol`, etc.), and `rt_renderscene`. Dependencies/integration: bridges high-level scene descriptions into internal renderer types from many included modules (`texture`, `light`, `render`, geometry classes, global state). Risks/study notes: API is thin and mutation-heavy; memory ownership is mostly raw `malloc`/custom allocators; `strcpy` into scene filename and pervasive C casts reflect legacy style, so this file is ABI-facing and worth treating cautiously if modifying interfaces.
