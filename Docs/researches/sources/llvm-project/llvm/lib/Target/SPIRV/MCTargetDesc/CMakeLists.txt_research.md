# Research: sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/CMakeLists.txt

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/MCTargetDesc/CMakeLists.txt`
- Purpose: builds `LLVMSPIRVDesc`, the SPIR-V MC/description layer.
- Key configuration: sources include base info, asm info, target desc, streamer, asm backend, code emitter, and inst printer; links `CodeGenTypes`, `MC`, `SPIRVInfo`, `Support`, `TargetParser`.
- Dependencies/integration: sits between target-info and full codegen, providing assembler/object emission support.
- Risks/study notes: useful for separating MC concerns from higher-level SPIR-V lowering.
