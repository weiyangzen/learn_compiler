# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferDeallocationOpInterface.td

## Purpose
Defines the TableGen operation interface used by ownership-based buffer deallocation.

## Important APIs/Data Structures
`BufferDeallocationOpInterface` declares hooks for operations to participate in ownership propagation, unique ownership materialization, and deallocation placement.

## Control Flow
ODS emits a C++ interface. The deallocation pass walks operations, calls interface hooks to update `DeallocationState`, and materializes ownership indicators or deallocations where needed.

## Dependencies
It includes `mlir/IR/OpBase.td` and pairs with C++ support types from `BufferDeallocationOpInterface.h`.

## Integration Points
Implemented by Bufferization operations and external models for control-flow/function-like operations used in deallocation pipelines.

## Risks
Incomplete process hooks force conservative unknown ownership or incorrect ownership propagation. Interface contract changes must be reflected in all external models.

## Test/Build Signals
Generated interface includes, successful deallocation pass build, and ownership-based deallocation lit tests are expected signals.
