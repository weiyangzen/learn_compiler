# Research: sources/mold/third-party/tbb/examples/task_group/sudoku/CMakeLists.txt

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/task_group/sudoku/CMakeLists.txt`
- Purpose: Builds the `sudoku` task-group example and defines run/perf targets.
- Key symbols/configuration: Single-source executable `sudoku.cpp`, TBB/thread linkage, IntelLLVM/MSVC warning-suppression define, args pointing at `input1`.
- Dependencies/integration: Uses common example CMake helpers and the repository-local sample input path.
- Risks/study notes: Only build metadata is visible here; runtime behavior depends on the unprovided `sudoku.cpp` and `input1` assets.
