# Research: sources/mold/third-party/tbb/examples/parallel_for/game_of_life/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/game_of_life/CMakeLists.txt`
Purpose: builds the `game_of_life` executable from evolution, main, and update-state sources. Important config: defines `_CONSOLE`, links `TBB::tbb` and threads, and adds run/light-test targets with thread-range and `-t` time arguments. Dependencies/integration: standard example CMake wiring. Risks/study notes: `_CONSOLE` affects GUI-related common code paths if present elsewhere.
