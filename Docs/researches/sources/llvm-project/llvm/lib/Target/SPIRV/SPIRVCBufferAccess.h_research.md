# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.h

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCBufferAccess.h`
- Purpose: declares the new-pass-manager wrapper for the cbuffer access rewrite.
- Important symbols/configuration:
  - `class SPIRVCBufferAccess : public OptionalPassInfoMixin<...>`
  - `PreservedAnalyses run(Module &M, ModuleAnalysisManager &AM);`
- Dependencies: only `llvm/IR/PassManager.h`.
- Integration role: lightweight pass entry point paired with the implementation and separate legacy-pass registration in the `.cpp`.
- Risks: none in the header; behavior is entirely in the implementation.
- Study notes: this file only establishes the pass API surface.
