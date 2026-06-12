# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/BufferOptimizations.cpp

## Purpose
Implements allocation hoisting, loop hoisting, and heap-to-stack promotion passes for buffer allocations.

## Important APIs/data structures
Passes are `BufferHoistingPass`, `BufferLoopHoistingPass`, and `PromoteBuffersToStackPass`. Core templates/classes include `BufferAllocationHoisting<StateT>`, `BufferAllocationHoistingState`, `BufferAllocationLoopHoistingState`, and `BufferPlacementPromotion`. Public helpers are `hoistBuffersFromLoops` and `createPromoteBuffersToStackPass`.

## Control Flow
The hoisting engine gathers alloc/alloca values, filters by `AllocationOpInterface` hoisting kinds, computes common dominator blocks over aliases, honors operand dependency blocks, walks upward through known control-flow interfaces, and moves allocations before the first live use in the chosen block. Loop hoisting only records moves that exit sequential loops when alias dominance permits. Stack promotion checks small allocation size, absence of an explicit dealloc, and an automatic allocation scope, then uses the allocation interface to build a promoted alloca and erase the original.

## Dependencies
Uses AllocationOpInterface, BufferUtils, Bufferization transform declarations, Func, MemRef, data layout, loop-like and region-branch interfaces, dominance/post-dominance/liveness from buffer utilities, and generated pass definitions.

## Integration Points
These passes can run before or after bufferization cleanup to reduce allocations and copies. Transform dialect `BufferLoopHoistingOp` calls `hoistBuffersFromLoops` directly.

## Risks
Moving allocations across unknown region control flow or loops can break semantics, so the implementation restricts movement to known interfaces. Stack promotion size checks rely on data layout and reject unsupported element types or potentially large dynamic shapes.

## Test/build signals
Tests should cover block hoisting, loop hoisting with back edges, unreachable blocks, alias escape from automatic allocation scopes, small/large static allocations, dynamic rank-derived allocations, and custom allocation-interface promotion.
