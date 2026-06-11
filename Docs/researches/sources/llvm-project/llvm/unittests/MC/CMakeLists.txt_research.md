# Research: sources/llvm-project/llvm/unittests/MC/CMakeLists.txt

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/CMakeLists.txt`
- Purpose: top-level MC unittest build orchestration.
- Important symbols/configuration: recursively adds target-specific subdirectories for built targets, links all configured targets plus DWARF/MC/Object/Support layers, and defines `MCTests` from generic MC test sources.
- Dependencies/integration/risk/study notes: this file shows the split between target-agnostic `MCTests` and target-specific sub-binaries. `LLVM_TARGETS_TO_BUILD` directly controls test surface.
