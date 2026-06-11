# Research: sources/llvm-project/llvm/test/Unit/CMakeLists.txt

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Unit/CMakeLists.txt`
Purpose: CMake entry for the LLVM unit-test lit suite. Important config: `add_lit_testsuite(check-llvm-unit ...)` points at `${CMAKE_CURRENT_BINARY_DIR}`, excludes from `check-all`, and depends on `UnitTests`. Dependencies/integration: wires CMake/ninja targets so GoogleTest binaries under `unittests` can be run via lit. Risks/study notes: deliberately minimal; any unit-suite behavior is in the Python configs, not here.
