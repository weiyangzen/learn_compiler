# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizerWrapper.h

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVStructurizerWrapper.h`
- Purpose: declares the new-pass-manager wrapper around the legacy SPIR-V structurizer.
- Important symbols: `SPIRVStructurizerWrapper::run(Function &, FunctionAnalysisManager &)`.
- Dependencies: LLVM pass manager only.
- Integration role: allows new PM pipelines to invoke the legacy structurizer implementation indirectly.
- Risks: wrapper semantics depend on the legacy pass manager bridge in the `.cpp`.
- Study notes: the wrapper preserves CFG analyses when the legacy pass reports changes, matching the CFG-centric nature of structurization.
