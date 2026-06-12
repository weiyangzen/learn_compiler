# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/IterationGraphSorter.h

## Purpose
This header declares the iteration graph sorter used to compute legal loop orders for sparse linalg kernels. It exposes a factory from `linalg.generic` and a `sort` method that returns a loop permutation or a null map on cycles.

## Important APIs/data structures
`SortMask` controls whether dense input/output tensors contribute ordering constraints, with variants for including all dense tensors, only dense tensors, or sparse-only constraints. `IterationGraphSorter` exposes `fromGenericOp`, `sort`, and `getNumLoops`.

Private state includes input tensor values and maps, output value and map, iterator types, adjacency and in-degree vectors, and `LoopOrderingStrategy`. Private helpers are `addConstraints` and `topoSort`.

## Control Flow
Clients construct a sorter from a demapped single-output sparse `linalg.generic`, then call `sort` with the desired mask and optional ignored value. The implementation builds ordering constraints and performs topological sorting. A returned null `AffineMap` indicates an unschedulable cyclic graph.

## Dependencies
The header includes SparseTensor pass option declarations and MLIR affine maps. It forward declares `Value`, iterator type enums, and `linalg::GenericOp`.

## Integration Points
The sorter is part of the scheduling phase that must run before sparsification. Its output can be attached through upstream sparse reinterpret/sort transformations so `Sparsification.cpp` sees a `sorted` op with identity indexing.

## Risks
Callers must choose `SortMask` carefully: omitting dense constraints can expose more sparse-friendly schedules but may miss dense-order dependencies. The sorter assumes the generic op shape is suitable for sparse scheduling and will assert if constructed from an unexpected op.

## Test/build signals
Tests should instantiate sorting through sparse reinterpret/scheduling passes and validate returned permutations for sparse-only, dense-including, and cyclic cases. Build signals include successful use from SparseTensor transform utilities.
