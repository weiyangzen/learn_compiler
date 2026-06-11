# Research: sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/CMakeLists.txt`
- Purpose: Builds the `parallel_preorder` example and defines run/perf/light-test targets.
- Key symbols/configuration: `set_common_project_settings(tbb)`, executable sources (`parallel_preorder.cpp`, `Graph.cpp`, `main.cpp`), links `TBB::tbb` and `Threads::Threads`, passes `${TBB_CXX_STD_FLAG}`.
- Dependencies/integration: Uses shared example CMake helpers from `../../common/cmake/common.cmake`.
- Risks/study notes: Light/perf args encode expected CLI contract; build is straightforward and oneTBB-centric.
