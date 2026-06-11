# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/main.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/main.cpp`
Application entry point and platform-specific startup wrapper. Non-mobile path parses CLI with Intel utility helpers, initializes a scene through `rt_newscene()`/`rt_initialize()` plus `readmodel()`, opens a `tachyon_video` window, and runs `main_loop()`; Win8 and iPhone branches hardcode/demo-load `balls.dat`. Depends on `api.hpp`, `parse.hpp`, UI/video code, oneTBB on some targets, and global display state. Risks: command-line parsing is intentionally narrow, some `argoptions` fields are unused legacy state, and rendering is window-centric even when display is notionally optional.
