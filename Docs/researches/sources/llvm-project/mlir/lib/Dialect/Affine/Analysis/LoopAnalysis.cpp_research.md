# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Analysis/LoopAnalysis.cpp

## Purpose

`LoopAnalysis.cpp` implements miscellaneous affine loop analysis utilities used by MLIR affine transformation code. The file focuses on loop trip-count reasoning, memory-access invariance and contiguity checks, vectorization eligibility checks for affine loop bodies, legality checks for shifting or tiling loop bodies, and cyclic dependence detection among affine memory accesses.

## Important APIs/data structures

- `DirectedOpGraph` is a private directed multigraph over `Operation *`. It owns `DGNode` records with DFS visit and finish numbers, supports node/edge insertion, and detects directed cycles with DFS.
- `getTripCountMapAndOperands(AffineForOp, AffineMap *, SmallVectorImpl<Value> *)` builds a trip-count affine map plus operands. Constant-bound loops produce a constant map; dynamic loops are handled by composing upper and lower bound affine value maps and applying ceil division by the loop step.
- `getConstantTripCount(AffineForOp)` returns the minimum constant result from the trip-count map, or `std::nullopt` if any result is non-constant or trip count computation fails.
- `getLargestDivisorOfTripCount(AffineForOp)` computes a known divisor for the trip count, using exact constants when possible and `AffineExpr::getLargestKnownDivisor()` otherwise.
- `isInvariantAccess(...)` has explicit instantiations for affine read/write interfaces and affine load/store ops. It composes and canonicalizes the access map, then checks whether the loop induction variable remains an operand.
- `getInvariantAccesses(Value iv, ArrayRef<Value> indices)` filters index values independent of an affine loop IV.
- `isContiguousAccess(...)` checks whether an affine read/write access varies along at most one memref dimension with respect to an IV and reports the contiguous memref dimension index.
- `isVectorizableLoopBody(...)` has overloads that optionally report the memory dimension used by contiguous vectorized accesses.
- `isOpwiseShiftValid(AffineForOp, ArrayRef<uint64_t>)` validates per-operation shifts in a loop body against SSA dominance use/def requirements.
- `isTilingValid(ArrayRef<AffineForOp>)` checks affine memory dependences for negative dependence components that would make default hyper-rectangular tiling illegal.
- `hasCyclicDependence(AffineForOp)` builds an operation-level dependence graph over affine read/write ops and asks `DirectedOpGraph` for cycles.

## Control Flow

Trip-count routines start by trying constant loop bounds. If bounds are not both constant, they require a single lower-bound result, construct `AffineValueMap`s for upper and lower bounds, subtract them, ceil-divide by step, and return the resulting affine map/operands. Constant trip count and largest-divisor utilities consume that map and summarize its result expressions.

Access analysis composes access/index maps before testing dependence on a loop IV. Contiguity analysis walks every result expression of the access map, maps dim/symbol expressions back to operands, and records the only memref dimension whose expression depends on the IV. Multiple varying dimensions reject contiguity; no varying dimension reports `-1`.

Vectorization eligibility uses `NestedPattern` matchers to reject loops containing affine conditionals, unsupported operand/result types, unknown region-holding ops, or vector transfer operations. It then walks affine loads and stores, rejects vector-element memrefs, and optionally invokes a caller-provided predicate that checks access contiguity and consistent memory dimension.

Shift legality walks loop body operations in reverse so uses are processed before definitions. Each result use is mapped to the ancestor operation in the loop body; mismatched shift values between a def and an in-body user reject the shift schedule.

Tiling validity gathers all affine read/write ops under the first loop and checks every pair at dependence depths from one through `numLoops + 1`. Dependence components with a strictly negative upper bound and non-singleton negative range reject tiling.

Cyclic dependence detection collects affine read/write accesses under a root loop, adds each as a graph node, checks pairwise dependences over common surrounding loop depths, adds graph edges for non-empty dependences, and returns whether the graph contains a DFS back edge.

## Dependencies

This file includes affine analysis, affine structures, nested matcher, utility, and affine value map headers. It uses MLIR affine ops/interfaces, `SliceAnalysis`, LLVM math helpers, debug logging, `SmallVector`, `DenseMap`, and standard library utilities such as `std::optional`, `std::gcd`, and `std::numeric_limits`.

Key called analysis helpers include `AffineValueMap::difference`, `composeSimplifyAndCanonicalize`, `checkMemrefAccessDependence`, `hasDependence`, `noDependence`, `getNestingDepth`, and `getNumCommonSurroundingLoops`.

## Integration Points

The exported functions live in `mlir::affine` and are declared in affine analysis headers. They are intended for affine transforms that need loop legality and vectorization preconditions, including loop tiling, loop fusion, vectorization, and dependence-based scheduling.

The vectorization checks integrate with `NestedMatcher.cpp` through `matcher::If`, `matcher::Op`, and `matcher::isLoadOrStore`. Dependence checks integrate with affine dependence analysis through `MemRefAccess` and `checkMemrefAccessDependence`, while trip-count utilities are reused by slice and fusion utilities in `Utils.cpp`.

## Risks

- `getTripCountMapAndOperands` rejects multi-result lower bounds by returning a null map, so analyses depending on it may conservatively fail on legal but more complex bounds.
- Contiguity checking assumes identity memref layout and emits an error for non-trivial layout maps.
- Vectorization rejects all conditionals, unknown regions, vector transfer matches, and vector-element memrefs, so it is intentionally conservative.
- `isOpwiseShiftValid` checks SSA dominance only, not memory dependences, as noted by the TODO.
- `isTilingValid` depends on dependence component precision; incomplete or failed dependence analysis can affect legality decisions.
- `hasCyclicDependence` builds a pairwise graph over all collected affine accesses, which can be expensive for large nests.

## Test/build signals

The file is compiled as part of the Affine dialect analysis library through the `Analysis` subdirectory under `mlir/lib/Dialect/Affine`. Useful validation signals are MLIR affine transformation tests that exercise trip-count simplification, vectorization legality, tiling legality, and cyclic dependence rejection. Debug output is gated by `DEBUG_TYPE "affine-loop-analysis"` and `LDBG`/LLVM debug streams, so debug builds can expose dependence and tiling decisions.
