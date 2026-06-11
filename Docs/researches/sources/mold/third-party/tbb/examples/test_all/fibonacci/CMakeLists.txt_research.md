# Research: sources/mold/third-party/tbb/examples/test_all/fibonacci/CMakeLists.txt

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/examples/test_all/fibonacci/CMakeLists.txt`
- Purpose: minimal CMake target for the TBB Fibonacci example used by the `test_all` example suite.
- Important configuration: `cmake_minimum_required(VERSION 3.5.0...3.31.3)`, `include(../../common/cmake/common.cmake)`, `set_common_project_settings(tbb)`, Linux-only `rt` link via generator expression, `TBB_CXX_STD_FLAG` compile option.
- Dependencies: imported target `TBB::tbb`, `Threads::Threads`, helper macro `add_execution_target`.
- Integration role: builds `fibonacci`, then registers a `run_fibonacci` execution target using the produced executable path.
- Risks: behavior depends on `common.cmake` definitions not shown here; `ARGS` is empty, so runtime coverage is just default example behavior unless outer harness overrides it.
- Study notes: this is a good reference for how bundled TBB examples are wired into CMake without extra install logic.
