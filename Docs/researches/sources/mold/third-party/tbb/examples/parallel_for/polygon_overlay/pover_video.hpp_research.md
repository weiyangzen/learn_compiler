# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/pover_video.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/pover_video.hpp`
Purpose: declares the `pover_video` GUI wrapper and related video globals/layout constants. Important symbols: global `gVideo`, frame-skip counters, `graphic_display()`, window size and map placement globals, `initializeVideo`, `rt_sleep`. Dependencies/integration: extends shared `video` infrastructure and is included indirectly by rendering-capable polygon code. Risks/study notes: on non-Windows `graphic_display()` always returns `true`, so GUI capability detection is approximate.
