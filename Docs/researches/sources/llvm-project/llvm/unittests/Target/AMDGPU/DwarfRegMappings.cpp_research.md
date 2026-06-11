# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/DwarfRegMappings.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/DwarfRegMappings.cpp`
- Purpose: validates DWARF register-number mappings for AMDGPU across wave32/wave64 modes and triples.
- Important symbols/config: tests specific encoding ranges for PC, EXEC, SGPRs, VGPRs, and AGPRs; checks round-tripping via `getDwarfRegNum`/`getLLVMRegNum` and asserts subregisters have no DWARF encoding.
- Dependencies/integration: constructs `GCNSubtarget` from real target machines for `gfx1010` with `+wavefrontsize32` or `+wavefrontsize64`.
- Risks/study notes: boundary cases around `VGPR511`/`VGPR512` document ABI-visible numbering changes between wave modes.
