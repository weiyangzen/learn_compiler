# Research: sources/mold/third-party/tbb/examples/parallel_for/seismic/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/seismic/CMakeLists.txt`
Purpose: builds the `seismic` simulation example with GUI support. Important config: sources are `universe.cpp`, `seismic_video.cpp`, `main.cpp`; links `TBB::tbb`, threads, and `UI_LIB_seismic`; optional `_CONSOLE` define depends on `EXAMPLES_UI_MODE`; defines run/perf/light execution targets. Dependencies/integration: standard shared example CMake setup. Risks/study notes: performance target uses `silent`; GUI/console behavior diverges by compile definition and runtime window availability.
