# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polymain.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polymain.hpp`
Purpose: declarations and global map pointers for polygon-overlay main helpers. Important symbols: `gPolymap1`, `gPolymap2`, `gResultMap`, plus declarations for parsing, generation, comparison, and RNG utilities. Dependencies/integration: included by overlay/video code to share globals and helper APIs. Risks/study notes: relies on `_MAIN_C_` macro discipline for single-definition behavior.
