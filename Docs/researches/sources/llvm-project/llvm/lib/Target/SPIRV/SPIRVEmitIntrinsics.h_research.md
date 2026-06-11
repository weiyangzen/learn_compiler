# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.h

Source group: `group-006581-7d734af96c3f`
Grouped report: `Docs/researches/groups/group-006581-7d734af96c3f_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.h`
- Purpose: small public declaration for the new pass-manager entry point `SPIRVEmitIntrinsicsPass`.
- Important symbols: stores `const SPIRVTargetMachine &TM`; exposes `run(Module &, ModuleAnalysisManager &)`.
- Integration role: adapter layer only. The implementation delegates to the legacy `SPIRVEmitIntrinsics` module pass in the `.cpp`, so this header is what other SPIR-V target code includes to schedule the pass in new-PM pipelines.
- Dependencies: only `llvm/IR/PassManager.h` plus forward declaration of `SPIRVTargetMachine`.
- Risks/study notes: almost no logic here; the real behavior lives in the `.cpp`. The main thing to note is that pass construction requires target-machine context, so this is not a purely target-agnostic IR pass.
