# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Utils/GPUUtils.h

## Purpose
Declares utility functions for GPU reduction kind conversion, kernel outlining, and sinking host-side computations into `gpu.launch` regions.

## Important APIs/data structures
`gpu::convertReductionKind` maps GPU all-reduce operations to `vector::CombiningKind`. `outlineKernelFunc` creates a `gpu.func` from a `gpu.launch` body and collects explicit/captured operands. `sinkOperationsIntoLaunchOp` moves beneficial operations into a launch to reduce external captures.

## Control flow
Outlining takes a launch region, creates a named kernel function, appends operands and captured values as function arguments, and rewrites the launch path. Sinking walks operations used inside the launch and moves selected computations based on a caller-provided predicate.

## Dependencies
Includes GPU dialect and vector ops plus MLIR support. Forward declares operation and value classes.

## Integration points
Used by kernel outlining and launch preparation passes declared in `Passes.td`. `convertReductionKind` supports lowering or rewriting `gpu.all_reduce`/`gpu.subgroup_reduce` toward vector combining semantics.

## Risks
Outlining must preserve symbol names, captures, region argument semantics, and memory attribution ordering. Sinking operations across region boundaries can break dominance or duplicate side effects if the predicate is too broad.

## Test/build signals
Tests should verify outlined kernel signatures, capture ordering, launch operand updates, reduction kind conversion, and safe sinking of pure index computations into launches.
