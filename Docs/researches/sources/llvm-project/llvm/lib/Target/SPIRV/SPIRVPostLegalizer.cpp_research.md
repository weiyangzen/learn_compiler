# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPostLegalizer.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPostLegalizer.cpp`
- Purpose: repairs SPIR-V type information after legalization by inferring missing SPIR-V types on new generic MIR instructions and inserting `ASSIGN_TYPE` pseudos needed for later type folding.
- Important symbols: `deduceResultTypeFromOperands`, `deduceTypeFromUses`, `deduceGEPType`, `deduceAndAssignTypeForGUnmerge`, `registerSpirvTypeForNewInstructions`, `ensureAssignTypeForTypeFolding`, and the pass entry `SPIRVPostLegalizer::runOnMachineFunction`.
- Dependencies: depends on `SPIRVGlobalRegistry`, `MachineIRBuilder`, GlobalISel generic opcodes, and two helpers declared `extern` from `SPIRVPreLegalizer.cpp`: `updateRegType` and `processInstr`.
- Integration role: runs after legalization to catch instructions inserted by legalization that bypassed pre-legalizer typing; also ensures auto-folded SPIR-V instructions have a nearby `ASSIGN_TYPE`.
- Risks: type inference is heuristic and use-driven; fallback assigns integer/vector-of-integer types when inference fails, which can mask upstream typing bugs. `G_LOAD`/`G_STORE` pointer deduction hardcodes `StorageClass::Function` in one path.
- Study notes: the worklist loop converges when no more instructions can be typed from current information. `G_UNMERGE_VALUES` is special-cased because it has multiple defs.
