# Research: sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/IRTranslatorBF16Test.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/GlobalISel/IRTranslatorBF16Test.cpp`
- Purpose: integration test for `IRTranslator` handling of `bfloat` on AArch64, including the effect of extended `LLT` support.
- Key symbols: local fixture parses IR, creates a `TargetMachine`, enables GlobalISel, runs `TargetPassConfig`, `MachineModuleInfoWrapperPass`, and `IRTranslator` through a legacy PM, then inspects produced `MachineFunction`/`MachineRegisterInfo`.
- Dependencies/integration/risks: toggles global `LLT::setUseExtended(true/false)` and expects success with extended LLT but `FailedISel` without it; because this mutates global type behavior, test ordering/isolation matters conceptually even though the file resets it before rerun.
