# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/universe.hpp

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/universe.hpp`
Purpose: declaration of the simulation state for seismic propagation. Important symbols/config: dimensions `UNIVERSE_WIDTH/HEIGHT`, padded `MaxWidth/MaxHeight`, arrays `S/V/T/M/D/L`, color map, material enum, pulse state, and public update APIs. Dependencies/integration: requires oneTBB partitioner and GUI drawing types; implemented in `universe.cpp`. Risks/study notes: the class is large and stack-hostile as a local object, which is why `Universe u` is global in `main.cpp`; padding constants are experimentally chosen for one size and may not generalize.
