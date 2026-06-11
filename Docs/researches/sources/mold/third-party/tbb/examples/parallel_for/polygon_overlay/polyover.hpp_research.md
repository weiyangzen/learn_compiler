# Research: sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polyover.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/polygon_overlay/polyover.hpp`
Purpose: public declarations for overlay implementations and validation helpers. Important symbols: serial, naive-parallel, split-parallel, CV, and ETS function signatures. Dependencies/integration: thin interface layer over `polyover.cpp` and `rpolygon.hpp`. Risks/study notes: function families expose different result container types, so callers need to know the accumulation strategy up front.
