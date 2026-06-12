# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/AllocationOpInterface.td

## Purpose
Defines the TableGen operation interface for allocation-like operations.

## Important APIs/Data Structures
`AllocationOpInterface` declares methods used to identify allocated values and hoisting behavior for allocation operations.

## Control Flow
ODS emits C++ interface classes. Operations that allocate buffers attach the interface, and bufferization optimization passes dispatch through it.

## Dependencies
It includes `mlir/IR/OpBase.td` and relies on generated C++ implementations for operation-specific behavior.

## Integration Points
The generated interface is included by `AllocationOpInterface.h` and implemented by allocation ops in Bufferization or other dialects.

## Risks
Interface methods must describe all allocated results consistently; incomplete modeling causes missed deallocations or illegal hoisting.

## Test/Build Signals
Generated `AllocationOpInterface.h.inc` and tests that query allocation ops through the interface are the build/test signals.
