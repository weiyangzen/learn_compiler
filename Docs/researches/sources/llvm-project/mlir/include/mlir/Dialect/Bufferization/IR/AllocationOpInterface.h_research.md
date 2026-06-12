# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/AllocationOpInterface.h

## Purpose
Provides the public C++ header for allocation operation interfaces and related allocation hoisting metadata.

## Important APIs/Data Structures
`HoistingKind` classifies allocation hoisting behavior. Generated interface declarations are included from `AllocationOpInterface.h.inc`.

## Control Flow
Allocation-like ops implement the generated interface. Buffer placement and optimization passes query the interface and hoisting kind to move or manage allocations safely.

## Dependencies
It depends on MLIR operation support and generated interface declarations from `AllocationOpInterface.td`.

## Integration Points
Used by bufferization passes that detect allocations, decide where they can be hoisted, and create or rewrite allocation operations.

## Risks
Wrong hoisting metadata can move allocations across semantic boundaries, changing lifetime or memory space behavior.

## Test/Build Signals
Generated interface include compilation and tests for allocation hoisting/buffer placement validate this header.
