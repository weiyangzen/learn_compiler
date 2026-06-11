# Research: sources/llvm-project/llvm/unittests/FuzzMutate/StrategiesTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/FuzzMutate/StrategiesTest.cpp`
- Purpose: end-to-end validation of multiple IR mutation strategies operating on parsed modules.
- Important symbols: mutator factories `createInjectorMutator` and template `createMutator<Strategy>`, helpers `IterateOnSource` and `mutateAndVerifyModule`, strategies including `InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`, `InsertFunctionStrategy`, `InsertCFGStrategy`, `InsertPHIStrategy`, `SinkInstructionStrategy`, `ShuffleBlockStrategy`.
- Dependencies: `IRMutator`, `Operations`, `RandomIRBuilder`, LLVM IR verifier, asm parser, fast-math flags, and randomized seeds.
- Integration role: checks strategy-level invariants after repeated mutation: modules remain verifier-clean; mutation can alter flags/predicates/operands; EH pads and special terminators are skipped safely; backend-specific legality like AMDGCN addrspace restrictions is preserved.
- Risks: most assertions are validity-focused rather than checking mutation quality or diversity. The helper mutates the same module repeatedly, so stateful interactions across iterations are part of the tested behavior.
- Study notes: this is the best map of the fuzz mutation subsystem. It shows which instruction properties are intentionally mutable (`nuw`, `nsw`, `exact`, `inbounds`, fast-math, cmp predicates) and which constructs are treated as sensitive (`musttail`, EHPads, token types, special intrinsics, GC/statepoint metadata).
