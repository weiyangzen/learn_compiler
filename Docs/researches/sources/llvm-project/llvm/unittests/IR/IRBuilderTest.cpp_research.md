# Research: sources/llvm-project/llvm/unittests/IR/IRBuilderTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/IRBuilderTest.cpp`
Purpose: large regression suite for `IRBuilder` instruction creation, intrinsic mangling/typing, scalable vector helpers, constrained FP generation, metadata/fast-math propagation, debug-info insertion via `DIBuilder`, and assorted convenience APIs.

Important symbols/configuration: fixture builds `Module`, `Function`, `BasicBlock`, `GlobalVariable`; major APIs include `CreateIntrinsic`, `CreateUnaryIntrinsic`, `CreateFMA`, `CreateStepVector`, `CreateVectorSpliceLeft/Right`, constrained FP controls (`setIsFPConstrained`, `setDefaultConstrainedExcept/Rounding`, `CreateConstrainedFP*`), lifetime intrinsics, `CreateCondBr` with branch weights, `CreateAggregateRet`, fast-math flag APIs and RAII guards, `CreateGlobalString`, debug-location propagation, `DIBuilder` insertion of labels/value/declare/assign records, `createArtificialSubprogram`, append-mode `DIBuilder`, macros/imported entities/finalization behavior.

Dependencies: `IRBuilder`, `DIBuilder`, debug metadata, many intrinsic headers including AArch64, `MDBuilder`, verifier, pattern matching, both `NoFolder` and `InstSimplifyFolder`.

Integration role: this is the main public-contract testbed for IRBuilder ergonomics and correctness, including how it threads type mangling, fast-math state, constrained-FP policy, and debug-info representation through emitted IR.

Risks: highly representation-sensitive. Many tests assume exact emitted opcode/intrinsic choice, exact fast-math flag copying rules, exact debug-record insertion order, and verifier expectations after DI mutations. The scalable-vector and intrinsic-mangling cases are especially important for ABI/tooling stability.

Study notes: break it into themes when reading: intrinsic emission, vector helpers, constrained FP, fast-math/wrap flags, then debug-info/DIBuilder integration. The `DIBuilder` test is especially useful because it shows how end-of-block debug record insertion is expected to behave in the new debug-info model.
