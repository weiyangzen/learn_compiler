# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/OptimizeAllocationLiveness.cpp

## Purpose
This pass shortens allocation live ranges by moving a deallocation operation to immediately after the last relevant user of the allocated buffer. It is a local optimization for function bodies after deallocation operations already exist.

## Important APIs/data structures
The pass wrapper is `OptimizeAllocationLiveness`. Helper functions include `happensBefore`, `findUserWithFreeSideEffect`, `hasMemoryAllocEffect`, and `collectAllocations`. The pass uses `BufferViewFlowAnalysis` to resolve aliases/views of an allocation result.

## Control Flow
For every memory-effect op in a non-external function, the pass checks whether it allocates memory. It only handles operations with exactly one allocation result. It then finds a single user with a `MemoryEffects::Free` effect and requires that dealloc op to be in the same block as the allocation. Using buffer-view flow, it resolves dependent values and scans users to find the latest non-dealloc user in the allocation block's operation order. If found, the dealloc operation is moved after that user.

## Dependencies
The file depends on BufferViewFlowAnalysis, generated pass definitions, Func dialect, MLIR operation/value APIs, side-effect interfaces, and LLVM debug logging.

## Integration Points
It can run after ownership/deallocation insertion and before lowering, reducing peak live ranges while preserving block-local control-flow constraints. It complements, rather than replaces, deallocation placement.

## Risks
The pass is deliberately narrow: multiple allocation results, multiple frees, frees in different blocks, and conditionally nested deallocs are skipped. The `happensBefore` helper is block/ancestor based and does not perform full control-flow scheduling. Moving a dealloc is only safe under the single-free same-block constraints enforced here.

## Test/build signals
Tests should cover successful dealloc movement, alias users through views, skipped external functions, multiple allocation results, multiple frees, different-block frees, no non-dealloc users, and preservation of nested conditional semantics.
