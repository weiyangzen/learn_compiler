# Research: sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.cpp`
- Purpose: schedules and repeatedly runs delta passes until complexity stops improving.
- Key symbols/config: CLI options `-delta-passes` and `-skip-delta-passes`; pass arrays `IR_Passes` and `MIR_Passes` are generated from `DeltaPasses.def`; helpers include `runAllDeltaPasses`, `runDeltaPassName`, `collectPassNames`, `handlePassList`, and public `runDeltaPasses`.
- Integration, risks, study notes: depends on `TestRunner`, `DeltaPass`, and many concrete reducer entry points. Pass names are validated eagerly, MIR/IR mode is selected from `Tester.getProgram().isMIR()`, and execution order is defined by the generated arrays.
