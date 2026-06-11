# Research: sources/llvm-project/llvm/unittests/FuzzMutate/OperationsTest.cpp

Source group: `group-007245-c18cda641393`
Grouped report: `Docs/researches/groups/group-007245-c18cda641393_research.md`

## `sources/llvm-project/llvm/unittests/FuzzMutate/OperationsTest.cpp`
- Purpose: exercises low-level operation descriptors and source predicates used by LLVM IR fuzz mutation operations.
- Important symbols: `parseAssembly`, custom `PrintTo` overloads for `Type/BasicBlock/Value/Constant`, gMock matchers `TypesMatch` and `HasType`, and many `llvm::fuzzerop` builders such as `splitBlockDescriptor`, `gepDescriptor`, `extractValueDescriptor`, `insertValueDescriptor`.
- Dependencies: `llvm/FuzzMutate/Operations.h`, `OpDescriptor.h`, IR classes, verifier, asm parser, and gMock-heavy assertions.
- Integration role: validates the operand-selection rules and builder functions that generate legal IR during fuzz mutations. Tests target scalar/vector/int/fp/pointer classification, block splitting semantics, EH/landingpad handling, PHI repair, GEP legality, and struct/array extract/insert indexing.
- Risks: many checks use `verifyModule` as the final oracle, so logical suboptimality may still pass if IR stays valid. Some helpers assert rather than report parse errors.
- Study notes: this file is useful for understanding the mutation DSL. The `SourcePreds[i].matches/generate` protocol is the core abstraction, and the split-block tests document delicate CFG invariants like preserving EH legality and updating PHI incoming edges.
