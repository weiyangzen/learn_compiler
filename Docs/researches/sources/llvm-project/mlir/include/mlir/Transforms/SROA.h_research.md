# Research: sources/llvm-project/mlir/include/mlir/Transforms/SROA.h

## Purpose
Declares the generic scalar replacement of aggregates utility for destructuring memory slots.

## Important APIs/Data Structures
`SROAStatistics` optionally tracks destructured slots, slots with memory benefit, and maximum subelement count. `tryToDestructureMemorySlots` takes destructurable allocation operations, an `OpBuilder`, `DataLayout`, and optional statistics.

## Control Flow
The utility attempts to destructure slots exposed by allocators and retries iteratively because one destructuring can enable another. It returns failure if no slot was destructured.

## Dependencies
Depends on `MemorySlotInterfaces`, `DataLayout`, `OpBuilder`, MLIR support aliases, and LLVM `Statistic`.

## Integration Points
The `sroa` pass integrates with dialect operations implementing `DestructurableAllocationOpInterface`, `DestructurableAccessorOpInterface`, and type-safety interfaces described in `Passes.td`.

## Risks
All aggregate accessors must be understood for safe destructuring. View-producing accessors require type-safe, in-bounds use guarantees. Statistics pointers are optional and must be valid when provided.

## Test/Build Signals
Tests should exercise full destructuring, no-op failure, iterative enabling, unused-field memory benefit accounting, max subelement tracking, and rejection when accessors lack required interfaces.
