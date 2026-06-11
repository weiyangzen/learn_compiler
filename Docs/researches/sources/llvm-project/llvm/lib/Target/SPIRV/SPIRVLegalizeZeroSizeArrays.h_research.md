# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizeZeroSizeArrays.h`
- Purpose: declares the new-PM pass wrapper for zero-size-array legalization.
- Important symbols: `SPIRVLegalizeZeroSizeArrays` with stored `const SPIRVTargetMachine &TM` and `run(Module &, ModuleAnalysisManager &)`.
- Dependencies/integration: forward-declares `SPIRVTargetMachine`; implementation uses target-mode checks (`isShader`, AMD vendor handling).
- Study note: like the pointer-cast pass, target-machine injection is required because legality is environment-sensitive.
