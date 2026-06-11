# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.h

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCtorDtorLowering.h`
- Purpose: declares the new-pass-manager wrapper for ctor/dtor lowering.
- Important symbols/configuration:
  - `SPIRVCtorDtorLoweringPass : public OptionalPassInfoMixin<...>`
  - `PreservedAnalyses run(Module &M, ModuleAnalysisManager &AM);`
- Dependencies: `llvm/IR/PassManager.h`.
- Integration role: public pass declaration paired with legacy-pass registration in the implementation.
- Risks: none visible in the header.
- Study notes: minimal API file; all substantive behavior is in the `.cpp`.
