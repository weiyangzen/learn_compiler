# Research: sources/mold/third-party/tbb/examples/graph/som/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/graph/som/CMakeLists.txt`
Purpose: builds the `som` example executable from `som_graph.cpp` and `som.cpp`. Important config: imports shared example settings via `../../common/cmake/common.cmake`, links `TBB::tbb` and `Threads::Threads`, applies `${TBB_CXX_STD_FLAG}`, and defines run/light-test execution targets with `LIGHT_ARGS 4`. Dependencies/integration: this is standard oneTBB example packaging, not algorithm code. Risks/study notes: execution targets assume helper macros from shared CMake; no tests beyond runnable targets.
