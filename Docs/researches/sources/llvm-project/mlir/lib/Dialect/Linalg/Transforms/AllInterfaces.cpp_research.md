# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/AllInterfaces.cpp

## Purpose

This file provides a single registration entry point for all external interface implementations associated with the Linalg dialect transforms.

## Important APIs/data structures

- `registerAllDialectInterfaceImplementations(DialectRegistry &registry)` is the aggregate registration function.
- It delegates to registration functions for bufferization, sharding, subset insertion, tiling, and value-bounds interfaces.
- `DialectRegistry` is the shared MLIR mechanism for adding external model extensions before dialect loading.

## Control Flow

The function performs a straight-line sequence of registration calls. Each callee adds its own dialect extension or external model attachment to the same registry.

## Dependencies

The file includes headers for Linalg external implementations of `BufferizableOpInterface`, sharding interfaces, subset insertion, tiling, and `ValueBoundsOpInterface`.

## Integration Points

Tools that want the complete set of Linalg transform-related external interfaces can call this one function instead of registering each interface family separately. This includes the value-bounds registration implemented in `ValueBoundsOpInterfaceImpl.cpp`.

## Risks

Because this is an aggregator, omissions are the main risk. If a new Linalg external interface implementation is added elsewhere but not listed here, clients relying on the aggregate registration function will silently miss that interface.

## Test/build signals

Build failures indicate missing headers or renamed registration functions. Runtime/interface tests should verify that a registry initialized through this function provides all expected Linalg external models.
