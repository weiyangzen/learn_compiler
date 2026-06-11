# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/resource.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/resource.hpp`
Purpose: duplicate Windows resource-ID header for the seismic example. Important symbols: same dialog/menu/icon constants as `gui/resource.h`. Dependencies/integration: included directly by `seismic_video.cpp` on Windows non-console builds. Risks/study notes: duplication means IDs must stay in sync manually.
