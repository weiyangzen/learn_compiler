# Research: sources/llvm-project/polly/include/polly/CodeGen/LoopGenerators.h

## Purpose
Declares helpers for generating scalar loops and abstract parallel OpenMP-style loops in LLVM IR.

## Important APIs/data structures
Defines `OMPGeneralSchedulingType`, global options `PollyNumThreads`, `PollyScheduling`, and `PollyChunkSize`, `createLoop`, `createDebugLocForGeneratedCode`, and abstract class `ParallelLoopGenerator`.

## Control flow
`createLoop` emits a guarded or unguarded loop with bounds, stride, predicate, analysis updates, and optional metadata annotation. `ParallelLoopGenerator::createParallelLoop` orchestrates creating a subfunction, storing external values in a struct, deploying runtime calls, and exposing a loop-body insertion point. Abstract methods let runtime-specific subclasses implement spawn/join and subfunction details.

## Dependencies
Depends on Polly `IRBuilder` and SCoP helpers; LLVM `BasicBlock`, `DataLayout`, `DominatorTree`, `Function`, `LoopInfo`, `Module`, `SetVector`, `Type`, and `Value`.

## Integration points
Used by `IslNodeBuilder` and OpenMP-specific subclasses (`GOMP`, `KMP`) when lowering parallel AST loops.

## Risks
Loop bound/predicate handling must preserve semantics. Parallel generation must correctly capture external values and keep generated subfunction analyses consistent.

## Test/build signals
Validated by scalar loop codegen tests, OpenMP codegen tests, and IR verifier/debug-info checks.
