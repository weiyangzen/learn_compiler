# Research: sources/mold/third-party/tbb/examples/graph/logic_sim/CMakeLists.txt

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/logic_sim/CMakeLists.txt`
- Purpose: build and register the `logic_sim` example.
- Important configuration: shared common CMake inclusion, TBB project settings, executable `logic_sim` from `test_all.cpp`, and linkage to `TBB::tbb` plus `Threads::Threads`.
- Integration role: defines regular and perf execution targets (`4` and `auto silent`), wiring the example into the shared examples harness.
- Study notes: only the build/test entry points are visible here; logic behavior lives elsewhere.
