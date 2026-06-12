# Research: sources/llvm-project/polly/include/polly/CodeGen/BlockGenerators.h

## Purpose
Declares `BlockGenerator`, the core helper for cloning/copying SCoP statement basic blocks into generated LLVM IR, including scalar-demotion support.

## Important APIs/data structures
Defines `BlockGenerator`, `VectorValueMapT`, `AllocaMapTy`, `EscapeUserVectorTy`, and `EscapeUsersAllocaMapTy`. Key methods include `copyStmt`, `copyBB`, `getOrCreateAlloca`, `finalizeSCoP`, `switchGeneratedFunc`, scalar load/store generation, conditional execution, outside-user handling, and memory-access address generation.

## Control flow
The generator copies statement blocks, remaps values through local/global maps, synthesizes SCEV-derived values, lowers scalar dependences through allocas, emits loads/stores for scalar and array accesses, handles traces, and finalizes scalar state after the generated SCoP.

## Dependencies
Depends on Polly IR builder, SCoP helpers, `ScopStmt`, `Scop`, `MemoryAccess`, `ScopArrayInfo`, `IslExprBuilder`, LLVM analyses (`LoopInfo`, `ScalarEvolution`, `DominatorTree`), LLVM IR classes, and ISL AST expression maps.

## Integration points
Used by `IslNodeBuilder` and region generation to materialize transformed schedules into LLVM IR.

## Risks
Scalar demotion is subtle, especially PHI and exit-PHI modeling that may require separate `.s2a` and `.phiops` storage. Incorrect value remapping or SCEV synthesis can miscompile generated SCoPs.

## Test/build signals
Header compilation validates declarations; Polly code-generation regression tests validate cloned blocks, scalar dependences, and generated memory accesses.
