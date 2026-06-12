# Research: sources/llvm-project/mlir/include/mlir/Dialect/SCF/Transforms/Transforms.h

## Purpose
Declares SCF transformation utility functions used by passes and transform ops.

## Important APIs/Data Structures
Functions convert `scf.forall` to `scf.for` or `scf.parallel`, convert `scf.parallel` to nested `scf.for`, fuse parallel ops, peel loops, tile parallel loops, pipeline loops, wrap while loops in zero-trip checks, and uplift while loops to for loops. `PipeliningOption` carries scheduling, annotation, epilogue, dynamic-loop, and predication callbacks.

## Control Flow
Utilities rewrite existing SCF ops in place or replace them with new structured loops/conditionals. Pipelining emits prologue/kernel/epilogue stages. Peeling splits full and partial iterations. While transformations rotate or pattern-match before/after regions.

## Dependencies
Depends on SCF IR, affine canonicalization utilities, MLIR support aliases, and LLVM ArrayRef.

## Integration Points
Used by SCF passes, transform ops, and pattern APIs. It is the main imperative rewrite surface for SCF loop transformations.

## Risks
Many functions assume specific loop structure, positive steps, or valid schedules. Some APIs can modify IR before failing, signaled by `modifiedIR` for pipelining. Fusion uses naive alias/dependency analysis unless customized.

## Test/Build Signals
Transform tests should validate each utility through passes or direct patterns, including dynamic bounds, partial iterations, reductions, invalid schedules, unsupported forall results, and while patterns that should or should not uplift.
