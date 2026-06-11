# Research: sources/llvm-project/llvm/unittests/MC/AMDGPU/DwarfRegMappings.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/AMDGPU/DwarfRegMappings.cpp`
- Purpose: checks AMDGPU DWARF register mapping round-trips for wave32 and wave64 modes across multiple triples.
- Important symbols/configuration: one-time target initialization via `std::once_flag`; `createTargetMachine` returns a fully configured target machine with feature strings `+wavefrontsize64` or `+wavefrontsize32`. Tests probe representative encoding ranges for PC, EXEC, scalar, vector, and accumulator registers.
- Dependencies/integration/risk/study notes: depends on `TargetMachine` and `MCRegisterInfo` rather than assembly/disassembly. This is ABI-relevant backend coverage: wrong DWARF mappings break debugger/unwinder interoperability without affecting codegen correctness.
