# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCAsmInfo.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/SPIRVMCAsmInfo.cpp`
- Purpose: defines SPIR-V assembly syntax properties.
- Key configuration: little-endian, no `.file` single-parameter form, no `.type/.size`, `MinInstAlignment = 4`, `CodePointerSize = 4`, comment string `;`, no function alignment, no visibility attrs, and always omits section directives.
- Dependencies/integration: implements `SPIRVMCAsmInfo`.
- Risks/study notes: reflects SPIR-V text format rather than ELF-like assembly; section suppression is unconditional.
