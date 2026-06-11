# Research: sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/CMakeLists.txt

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/CMakeLists.txt`
Purpose: builds the recursive-fibonacci migration example. Important config: target `recursive_fibonacci` from `fibonacci.cpp`, links `TBB::tbb`, `Threads::Threads`, and Linux `rt`; defines default run args `30 16 20 1` and perf args `50 5 20`. Dependencies/integration: depends on shared common CMake helpers. Risks/study notes: runtime behavior is parameter-sensitive because recursion depth and cutoff drive task explosion.
