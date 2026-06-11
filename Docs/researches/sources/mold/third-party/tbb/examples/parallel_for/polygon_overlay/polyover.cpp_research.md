# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polyover.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polyover.cpp`
Purpose: serial and multiple parallel implementations of overlaying two rectangle maps, illustrating different accumulation strategies. Important symbols: `OverlayOnePolygonWithMap`, `SerialOverlayMaps`, `NaiveParallelOverlay`, domain-splitting type `blocked_range_with_maps`, and split-based variants using `spin_mutex`, `concurrent_vector`, or `enumerable_thread_specific`. Dependencies/integration: built atop `RPolygon`, globals from `pover_global.hpp`, common thread helpers, and GUI timing output. Risks/study notes: result maps are shared mutable containers in some variants, so scalability is lock-sensitive; split logic duplicates polygons spanning partitions via `RPolygon_flagged`; repeated `clear()`/reuse across thread counts assumes callers do not inspect prior results after timing.
