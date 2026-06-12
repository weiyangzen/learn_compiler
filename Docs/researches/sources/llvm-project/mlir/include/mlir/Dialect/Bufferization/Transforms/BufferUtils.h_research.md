# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/BufferUtils.h

## Purpose
Declares utility analyses and helpers for passes that optimize already-bufferized IR.

## Important APIs/Data Structures
`BufferPlacementAllocs`, `findCommonDominator`, `BufferPlacementTransformationBase`, `getGlobalFor`, `removeSymbol`, and `insertSymbol` are the main APIs.

## Control Flow
Buffer placement utilities discover allocation/deallocation pairs, use liveness and buffer view flow information to find legal insertion points, and update symbol tables when operations are removed or inserted.

## Dependencies
It depends on liveness, arith constants, buffer view flow analysis, builders, builtin ops, dominance, dialect conversion, and memref global declarations.

## Integration Points
Used by buffer hoisting, allocation liveness optimization, and constant-to-global materialization during or after bufferization.

## Risks
Dominance/liveness errors can move allocations or deallocations to unsafe positions. Symbol table updates must stay synchronized with IR mutations.

## Test/Build Signals
Build signals are transform library compilation; tests for buffer hoisting, allocation liveness, and global constant materialization validate behavior.
