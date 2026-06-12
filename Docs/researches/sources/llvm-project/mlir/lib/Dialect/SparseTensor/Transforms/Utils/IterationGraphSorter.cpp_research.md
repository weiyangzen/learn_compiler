# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/IterationGraphSorter.cpp

## Purpose
This file implements iteration graph sorting for sparse linalg kernels. It builds ordering constraints between loop dimensions from tensor level maps and returns a topological loop-order permutation, with a strategy option that can prefer dense dimensions in outer loops.

## Important APIs/data structures
Implemented APIs include `IterationGraphSorter::fromGenericOp`, the private constructor, `sort`, `addConstraints`, and `topoSort`.

Important local helpers are `AffineDimFinder`, `AffineDimCollector`, mask helpers, and `getLoopSparsityRank`. State includes input tensors, output tensor, input/output loop-to-level affine maps, iterator types, adjacency matrix `itGraph`, in-degree vector, and `LoopOrderingStrategy`.

## Control Flow
`fromGenericOp` asserts the generic op is demapped, sparse, and single-output, then captures input maps, output map, operands, and iterator types. `sort` clears graph state, adds constraints for sparse inputs and optionally dense inputs/outputs according to `SortMask`, skips an optional ignored value, then calls `topoSort`.

`addConstraints` walks adjacent level expressions in each tensor map. For simple affine dim expressions it adds pairwise ordering edges between dims. For compound expressions it picks representative reduction dimensions, orders those, orders all dimensions before representatives, and adds cross-expression constraints so affine reductions occur in sparse tensor level order. `topoSort` repeatedly chooses zero-in-degree parallel loops before reduction loops, optionally selecting the densest candidate first under `kDenseOuter`, and returns null `AffineMap` on cycles.

## Dependencies
The file depends on `IterationGraphSorter.h`, linalg IR, SparseTensor IR, structured op utilities, affine expression visitors, and builtin types. It uses SparseTensor encoding queries and level-type predicates to rank loop sparsity.

## Integration Points
This sorter is used by sparse reinterpret/scheduling logic before `Sparsification.cpp` expects a `sorted` generic op. Its output loop permutation feeds later sparse codegen legality: cyclic graphs or poor ordering can make sparsification fail or miss parallelization opportunities.

## Risks
The graph uses an O(n^2) adjacency matrix, which is fine for typical linalg ranks but not designed for very high loop counts. Compound affine handling picks representative dimensions and has assumptions about reduction preference. `getLoopSparsityRank` examines only simple dim accesses and may under-rank complex affine accesses. Null affine map results must be handled by callers as scheduling failure.

## Test/build signals
Tests should cover acyclic and cyclic iteration graphs, sparse-only versus dense-including masks, ignored tensors, simple and compound affine maps, reduction-loop placement, and `kDenseOuter` ordering. Build signals are compilation with affine visitor and linalg sparse scheduling users.
