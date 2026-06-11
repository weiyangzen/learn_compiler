# Research: sources/llvm-project/llvm/test/TableGen/depfile.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/depfile.td`
Driver-level test for `-d` depfile emission. It verifies that depfiles always include the primary input path for file-based input and become target-only when reading from stdin. Integration role is build-system correctness for Ninja/CMake incremental rebuilds.
