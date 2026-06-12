# Research: sources/llvm-project/polly/lib/CodeGen/LoopGenerators.cpp

## Purpose
This file provides shared helpers for emitting scalar LLVM loops and the common orchestration used by Polly's OpenMP parallel-loop generators.

## Important APIs/data structures
It defines global OpenMP settings `PollyNumThreads`, `PollyScheduling`, `PollyChunkSize`, the `PollyVectorizeMetadata` option, `polly::createLoop`, `ParallelLoopGenerator::createParallelLoop`, `createSubFnDefinition`, `storeValuesIntoStruct`, `extractValuesFromStruct`, and `createDebugLocForGeneratedCode`. Core structures are LLVM `BasicBlock`, `PHINode`, `LoopInfo`, `DominatorTree`, `StructType`, `AllocaInst`, and Polly `ScopAnnotator`.

## Control flow
`createLoop` splits the insertion block into a canonical loop shape, optionally guarded by a pre-loop condition. It creates preheader, header, phi induction variable, increment, latch condition, exit block, and updates `LoopInfo` and `DominatorTree`. Parallel orchestration packs used caller values into an entry-block struct alloca, asks a backend to create a subfunction and induction variable, adjusts the OpenMP upper bound to match runtime `<` semantics, and deploys execution through the backend.

## Dependencies
The implementation depends on Polly options, `ScopDetection` for the skip attribute, LLVM data layout, debug metadata, loop/dominator analysis, and block-splitting utilities. Backend-specific runtime calls are implemented in the GOMP and KMP files.

## Integration points
`IslNodeBuilder` calls `createLoop` for sequential generated loops and uses `ParallelLoopGenerator` subclasses for parallel AST nodes. The generated metadata feeds later LLVM vectorization decisions when enabled.

## Risks
The generated loop assumes `LB`, `UB`, and `Stride` types have already been widened enough, and uses `CreateNSWAdd` for the induction increment. Wrong guard selection, predicate mismatch, or stale analysis updates can corrupt later passes. The context struct is a raw positional ABI between caller and outlined function, so ordering of `SetVector<Value *>` must remain stable.

## Test/build signals
Relevant tests are Polly codegen checks for loop CFG shape, one-iteration and zero-iteration loops, metadata emission, outlined parallel value capture, and debug-location preservation. Build failures would usually appear as LLVM API drift in block splitting, loop analysis, or opaque pointer handling.
