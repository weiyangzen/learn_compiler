# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polymain.cpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polymain.cpp`
Purpose: main program, CLI parser, polygon-map generation, validation, comparison, RNG helpers, and stream formatting for the polygon-overlay demo. Important symbols/config: `_MAIN_C_` enables global definitions; `ParseCmdLine` handles thread range and flags like `--polys`, `--size`, `--seed`, `--csv`, `--grainsize`, `--use_malloc`; `GenerateMap` grows axis-aligned rectangles to tile the map; `CheckPolygonMap` and `ComparePolygonMaps` validate outputs. Dependencies/integration: depends on global state from `pover_global.hpp`, rendering setup from `pover_video.hpp`, and overlay algorithms from `polyover.hpp`. Risks/study notes: map generation is randomized but seeded for reproducibility; several checks print and `Usage()` exits directly; `GenerateMap` mutates the `gNPolygons` global when filling holes, so “requested polygons” becomes “actual polygons”.
