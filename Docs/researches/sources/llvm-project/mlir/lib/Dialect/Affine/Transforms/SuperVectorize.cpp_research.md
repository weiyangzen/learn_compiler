# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/SuperVectorize.cpp

## Purpose

This file implements the MLIR Affine dialect super-vectorization pass and its reusable vectorization utilities. It rewrites selected `affine.for` loop nests into loops that operate on `vector` types, replacing affine loads/stores with `vector.transfer_read` and `vector.transfer_write`, widening scalar operations, broadcasting uniform operands, and optionally vectorizing simple reductions.

The file also contains a long design note explaining the intended abstraction: "super-vectors" are target-independent vector shapes that encode loop chunking, memory contiguity, and later lowering constraints in vector types before more target-specific lowering occurs.

## Important APIs/data structures

Key public entry points are:

- `affine::vectorizeChildAffineLoops(Operation *parentOp, bool vectorizeReductions, ArrayRef<int64_t> vectorSizes, ArrayRef<int64_t> fastestVaryingPattern)`: discovers parallel child affine loops and vectorizes matching nests.
- `mlir::affine::vectorizeAffineLoops(Operation *parentOp, DenseSet<Operation *> &loops, ArrayRef<int64_t> vectorSizes, ArrayRef<int64_t> fastestVaryingPattern, const ReductionLoopMap &reductionLoops)`: vectorizes an explicit loop set.
- `mlir::affine::vectorizeAffineLoopNest(std::vector<SmallVector<AffineForOp, 2>> &loops, const VectorizationStrategy &strategy)`: vectorizes a single explicit loop nest using a caller-provided strategy.
- `Vectorize::runOnOperation()`: pass driver generated from `AffineVectorizeBase`, operating on `func::FuncOp`.

Core local data structures are:

- `VectorizationState`: owns the builder, replacement maps, vector-loop metadata, mask map, and current `VectorizationStrategy`.
- `VectorizationStrategy`: consumed from affine utility headers and populated here with vector sizes, loop-to-vector-dimension assignments, and reduction loop descriptors.
- `NestedPattern`, `NestedMatch`, `NestedPatternContext`: used to find recursive affine loop patterns.
- `ReductionLoopMap` and `LoopReduction`: describe supported reduction loops and reduction kinds.

The state tracks separate mappings for vector replacements, scalar replacements that survive in the vector loop, and scalar replacements for reduced loop results. This distinction is critical because affine indices remain scalar even while arithmetic and memory values become vectors.

## Control Flow

The pass starts in `Vectorize::runOnOperation()`, validates that `fastestVaryingPattern` matches `vectorSizes`, rejects reduction vectorization for non-1D vectors, rejects non-positive vectorization factors, and calls `vectorizeChildAffineLoops()`.

`vectorizeChildAffineLoops()` walks the parent operation to collect loops that `isLoopParallel()` accepts. If reduction vectorization is enabled, it also records supported reductions for loops with iter operands. It then calls `vectorizeLoops()`.

`vectorizeLoops()` builds a 1D, 2D, or 3D `NestedPattern` with `makePattern()`. Pattern filters require loops to be in the candidate loop set, pass `isVectorizableLoopBody()`, and optionally vary along the requested fastest-varying memref dimension. Matches are partitioned into intersection buckets so that only one overlapping match is successfully vectorized per bucket.

For each candidate match, `analyzeProfitability()` greedily maps vector dimensions to loops, preferring inner loops for faster vector dimensions. `vectorizeRootMatch()` extracts matched loops by nesting level and calls `vectorizeLoopNest()`.

`vectorizeLoopNest()` creates a fresh `VectorizationState`, verifies the scalar root is still vectorizable, walks the scalar loop nest in preorder, and dispatches each operation through `vectorizeOneOperation()`. If any operation fails, it erases any partially constructed vector loop and leaves the scalar loop intact. If all operations vectorize, reduction scalar results are patched, the scalar root loop is erased, and the new vectorized loop nest remains in place.

Operation-specific vectorization includes:

- `vectorizeAffineForOp()`: clones loop bounds, scales the step for vectorized dimensions, vectorizes iter operands, registers new IV and iter-arg mappings, creates final scalar reduction values when needed, and optionally creates a mask for tail reduction iterations.
- `vectorizeAffineLoad()` and `vectorizeAffineStore()`: compute scalar indices, reject cases where one vectorized IV drives multiple indices, infer a permutation map, and emit vector transfer operations.
- `vectorizeConstant()`: builds dense vector constants and creates scalar replacements for index constants that are still needed as affine indices.
- `vectorizeAffineApplyOp()`: recreates affine apply operations with scalar replacements.
- `widenOp()`: generic fallback for regionless operations that support the same operation name over vector operands and result types.
- `vectorizeAffineYieldOp()`: widens yields and inserts masked select logic for reduction tails.

## Dependencies

This implementation depends on:

- Affine analysis and utilities: loop parallelism, vectorizable loop body checks, affine dependence helpers, nested pattern matching, affine map composition, and reduction matching.
- Affine IR: `AffineForOp`, `AffineLoadOp`, `AffineStoreOp`, `AffineYieldOp`, `AffineApplyOp`, `AffineMinOp`.
- Vector dialect: `vector::TransferReadOp`, `vector::TransferWriteOp`, `vector::BroadcastOp`, `vector::CreateMaskOp`, vector reductions, permutation-map utilities.
- Arith dialect: scalar/vector constants, select, and reduction combiner creation.
- Func dialect and pass infrastructure: pass operation type and diagnostics.
- `IRMapping` and `OpBuilder`: replacement tracking and IR cloning/construction.

## Integration Points

The file defines the `affine-vectorize` pass implementation declared by Affine transform pass TableGen output. It exposes utility functions in the `mlir::affine` namespace so other passes can request vectorization without going through command-line pass options.

The generated IR intentionally uses vector transfer operations rather than target-specific vector loads/stores. This integrates with later vector lowering passes that materialize concrete hardware operations, shuffles, DMA-based copies, or library calls.

The code also integrates with affine loop analysis by requiring parallel loops, checking memory access contiguity through `isVectorizableLoopBody()`, and using `ReductionLoopMap` only for loops proven to have supported reductions.

## Risks

The supported pattern rank is limited to 1D, 2D, or 3D. Higher-rank vector size lists silently produce no pattern and therefore no vectorization.

Reduction vectorization is intentionally restricted to 1D vectorization and unit-step vectorized reduction loops. Non-unit reduction steps, multidimensional reductions, and unsupported reduction combiners are rejected or not discovered.

The generic widening path assumes regionless operations preserve semantics when operand and result types are widened to vector types under the same operation name. Operations without vector semantics can fail verification later if admitted incorrectly.

Memory access vectorization rejects some legal cases, including loads whose non-identity map operands are affine.apply results and accesses where a vectorized IV drives multiple memref indices. Stores also reject permutation maps with broadcast dimensions.

The profitability model is deliberately simple. It greedily maps vector dimensions based on pattern depth and does not model loop extent, layout permutations, fusion impact, or target cost.

Partial vector loops are modeled through vector transfer semantics and, for reductions, explicit masks. Non-reduction stores do not add custom masks here, so correctness relies on vector transfer semantics and downstream handling of out-of-bound or partial transfers.

## Test/build signals

Build coverage comes through the Affine transform library and pass registration. This source includes generated pass definitions from `mlir/Dialect/Affine/Transforms/Passes.h.inc`, so TableGen pass generation must be present.

Useful test signals are MLIR pass tests that run `-affine-super-vectorize` with:

- 1D and 2D `virtual-vector-size` options.
- Matching and mismatched `test-fastest-varying` patterns.
- `vectorize-reductions=true` for supported reductions.
- Negative tests for non-positive vector sizes and multidimensional reduction vectorization.
- FileCheck expectations for `vector.transfer_read`, `vector.transfer_write`, `vector.broadcast`, vector constants, `vector.create_mask`, and `vector.reduction`.

Regression tests should also exercise rollback behavior: when one nested operation cannot vectorize, the original scalar loop nest should remain and partially emitted vector IR should be erased.
