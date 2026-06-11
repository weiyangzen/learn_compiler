# Research: sources/mold/third-party/tbb/examples/graph/dining_philosophers/CMakeLists.txt

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/dining_philosophers/CMakeLists.txt`
- Purpose: build and register execution targets for the `dining_philosophers` TBB graph example.
- Important configuration: includes shared `../../common/cmake/common.cmake`, applies `set_common_project_settings(tbb)`, links `TBB::tbb` and `Threads::Threads`, and applies `${TBB_CXX_STD_FLAG}`.
- Integration role: defines `run_dining_philosophers` with `auto 5` and a lighter test target with `auto 3`, so the example is wired into the examples/test harness rather than being a standalone ad hoc build.
- Study notes: no custom compile definitions or platform branches here; behavior is mostly inherited from the shared common CMake module.
