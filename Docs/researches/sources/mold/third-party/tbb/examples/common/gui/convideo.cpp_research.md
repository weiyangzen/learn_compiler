# Research: sources/mold/third-party/tbb/examples/common/gui/convideo.cpp

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/gui/convideo.cpp`
Console/non-window implementation of the `video` abstraction. It allocates a raw pixel buffer, tracks FPS if enabled, and provides a `drawing_area` over the global image state, but does not actually display frames. Study note: `init_window()` returns `false` even after setup, so callers must understand this backend as a non-graphical fallback.
