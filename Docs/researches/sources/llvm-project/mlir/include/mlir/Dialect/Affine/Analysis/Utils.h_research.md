# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Analysis/Utils.h

## Purpose
Declares general Affine analysis utilities for loop-nest state collection, memref dependence graphs, computation slices, memref regions, bounds checking, memory footprint estimation, and constrained min/max simplification.

## Important APIs/data structures
`LoopNestStateCollector` records affine/non-affine memory ops and frees. `MemRefDependenceGraph` models top-level block operations as nodes with memory/SSA dependence edges. `ComputationSliceState` stores loop IVs, slice bound maps, operands, and insertion point. `MemRefRegion` represents constrained accessed data space.

## Control flow
Typical flow is collect memory ops, initialize a dependence graph for a block, compute slice bounds from dependence constraints, validate/maximize slices, and derive memref regions or costs for transformations.

## Dependencies
Includes affine structures and affine ops, and relies on MLIR block/location/value/operation abstractions.

## Integration points
Supports loop fusion, data copy generation, footprint analysis, bound checking, scalar replacement, and affine min/max simplification under constraints.

## Risks
Several routines return failure or `std::nullopt` when constraints cannot be proven. Graph construction is conservative around unknown region-holding operations and non-affine memory effects.

## Test/build signals
Tests should cover dependence graph edges, computation slice validity/maximality, memref region bounding boxes, out-of-bounds diagnostics, common loop-depth computation, and conservative failure paths.
