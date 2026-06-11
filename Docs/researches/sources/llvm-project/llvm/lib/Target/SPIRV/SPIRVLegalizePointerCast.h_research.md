# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.h`
- Purpose: declares the pass wrapper for pointer-cast legalization.
- Important symbols: `SPIRVLegalizePointerCast`, storing `const SPIRVTargetMachine &TM` and exposing `run(Function &, FunctionAnalysisManager &)`.
- Dependencies/integration: forward-declares `SPIRVTargetMachine`; implementation requires target-specific registry/subtarget state from the TM.
- Study note: constructor injection of `TM` explains why legalization logic can query per-function subtarget data.
