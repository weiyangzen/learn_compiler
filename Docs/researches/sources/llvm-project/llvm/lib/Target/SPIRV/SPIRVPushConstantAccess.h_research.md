# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPushConstantAccess.h`
- Purpose: declares the new-PM `SPIRVPushConstantAccess` pass and stores a `SPIRVTargetMachine` reference.
- Important symbols: constructor taking `const SPIRVTargetMachine &`, `run(Module &, ModuleAnalysisManager &)`.
- Dependencies: `SPIRVTargetMachine.h` and LLVM pass manager.
- Integration role: lightweight API surface for the push-constant access rewrite pass.
- Risks: none in the header.
- Study notes: consistent with other SPIR-V module-pass wrappers in this subset.
