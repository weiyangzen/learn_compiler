# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/pover_global.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/pover_global.hpp`
Purpose: central configuration/global-state header for polygon-overlay. Important symbols/config: `_MAIN_C_`/`DEFINE` macros, draw offsets, thread range globals, CSV output handle, border size, debug-vs-release defaults for polygon count/map size/grainsize, RNG seed, and `gIsGraphicalVersion`. Dependencies/integration: consumed nearly everywhere in this example. Risks/study notes: many mutable globals make control flow easy to follow in a demo but brittle for reuse or tests.
