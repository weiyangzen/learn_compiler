# Research: sources/mold/third-party/tbb/examples/common/cmake/common.cmake

Source group: `group-007394-3b40bb833607`
Grouped report: `Docs/researches/groups/group-007394-3b40bb833607_research.md`

## `sources/mold/third-party/tbb/examples/common/cmake/common.cmake`
Reusable example CMake helpers. `set_common_project_settings` adds shared headers, finds TBB and Threads, and enforces C++11/non-GNU extensions; `add_execution_target` creates custom run targets, injecting TBB’s DLL directory into `PATH` on Windows. Integration role is the common build scaffold for examples.
