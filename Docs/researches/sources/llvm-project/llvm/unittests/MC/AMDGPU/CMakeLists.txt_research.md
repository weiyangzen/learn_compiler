# Research: sources/llvm-project/llvm/unittests/MC/AMDGPU/CMakeLists.txt

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/CMakeLists.txt`
- Purpose: build config for AMDGPU MC unit tests.
- Important symbols/configuration: adds include paths into `lib/Target/AMDGPU` source and build trees, links AMDGPU codegen/desc/disassembler/info plus generic MC layers, and builds `Disassembler.cpp` and `DwarfRegMappings.cpp`.
- Dependencies/integration/risk/study notes: unlike many unit targets, this reaches into target-private headers/generated files via include directories, so build-layout assumptions matter.
