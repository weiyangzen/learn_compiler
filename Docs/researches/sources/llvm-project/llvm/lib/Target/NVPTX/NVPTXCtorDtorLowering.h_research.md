# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.h

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXCtorDtorLowering.h`
- Purpose: declaration of the new-pass-manager entry point for ctor/dtor lowering.
- Important symbols/configuration: `NVPTXCtorDtorLoweringPass::run`.
- Dependencies: `llvm/IR/PassManager.h`, forward declarations for `Module`.
- Integration role: exposes the modern pass form parallel to the legacy factory in the `.cpp`.
- Risks: none in the header itself.
- Study notes: comment explicitly defines the pass contract as lowering global ctors/dtors to special kernels.
