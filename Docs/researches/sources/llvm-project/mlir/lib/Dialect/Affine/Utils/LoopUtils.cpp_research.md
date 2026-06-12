# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Utils/LoopUtils.cpp

## Purpose

This file implements a broad set of Affine dialect loop transformation utilities. It covers loop promotion, skewing, tiling, unrolling, unroll-and-jam, interchange and permutation, imperfect-nest tiling primitives, loop coalescing, mapping SCF loops to processor IDs, explicit affine data-copy generation, loop gathering, canonical affine-for construction, full-tile separation, and invariant-loop counting.

The file is the main implementation bucket for reusable loop transformations used by Affine passes and related transformations.

## Important APIs/data structures

Major public APIs implemented here include:

- `promoteIfSingleIteration(AffineForOp forOp)`: removes a one-iteration loop and splices its body into the parent block.
- `affineForOpBodySkew(AffineForOp forOp, ArrayRef<uint64_t> shifts, bool unrollPrologueEpilogue)`: rewrites a loop body into shifted loop chunks.
- `tilePerfectlyNested()` and `tilePerfectlyNestedParametric()`: tile perfectly nested affine loop bands using static or SSA tile sizes.
- `getPerfectlyNestedLoops()`, `isPerfectlyNested()`, and `gatherLoops()`: discover loop nests and group loops by depth.
- `loopUnrollFull()`, `loopUnrollUpToFactor()`, `loopUnrollByFactor()`, `loopUnrollJamUpToFactor()`, and `loopUnrollJamByFactor()`: perform affine loop unrolling and unroll-and-jam.
- `interchangeLoops()`, `isValidLoopInterchangePermutation()`, `permuteLoops()`, and `sinkSequentialLoops()`: reorder perfectly nested loops with dependence checks where applicable.
- `tile(ArrayRef<AffineForOp>, ArrayRef<uint64_t>, ...)`: stripmine and sink loops for generalized tiling of imperfect nests.
- `coalesceLoops()` and `coalescePerfectlyNestedAffineLoops()`: linearize normalized perfectly nested loop bands.
- `mapLoopToProcessorIds(scf::ForOp, ArrayRef<Value>, ArrayRef<Value>)`: maps an SCF loop to a linearized processor-id space by changing lower bound and step.
- `affineDataCopyGenerate(...)` and `generateCopyForMemRegion(...)`: create fast-memory buffers and copy-in/copy-out code for affine memory regions.
- `createCanonicalizedAffineForOp()`: creates an affine loop after composing and canonicalizing bound maps.
- `separateFullTiles()`: creates an affine-if split between full-tile and partial-tile loop nests.
- `numEnclosingInvariantLoops(OpOperand &)`: counts enclosing loop-like ops for which an operand is invariant.

Important local data structures include `StrideInfo` for DMA/copy stride metadata, `AffineCopyOptions` and `CopyGenerateResult` from the public API, `MemRefRegion` for accessed memory bounding boxes, `FlatAffineValueConstraints` for polyhedral bounds, and `IRMapping` for clone remapping.

## Control Flow

Single-iteration promotion checks for a constant trip count of one, rewrites IV uses to a lower-bound value, replaces iter args and yielded loop results, splices the body into the parent block, and erases the loop.

Skewing first requires a constant trip count and valid per-operation shifts. It groups operations by shift, sweeps shift intervals, creates shifted loop chunks with cloned operations and remapped IVs, promotes single-iteration chunks, erases the original loop, and optionally fully unrolls prologue/epilogue chunks.

Perfect-nest tiling runs shared prechecks: no loop results, perfect nesting, and hyper-rectangular index sets. It constructs placeholder tile-space and intra-tile loops, moves the original body into the innermost point loop, sets bounds either from constant tile sizes or SSA tile parameters, replaces original IVs with intra-tile IVs, and erases the old root loop.

Unrolling optionally creates a cleanup loop when the trip count is not divisible by the factor, scales the original loop step, clones loop-body operations with IV remaps, fixes yielded values for iter args, and promotes if the transformed loop becomes single-iteration. Unroll-and-jam additionally gathers jam sub-blocks, duplicates iter args/results for each jammed copy, clones inner sub-blocks into place, fixes loop-carried operands/yields, and creates reduction ops to combine duplicated loop results when supported.

Loop interchange and permutation manipulate blocks by splicing operations rather than cloning. `isValidLoopInterchangePermutation()` uses dependence components and rejects iter-arg loops because that dependence analysis does not model loop-carried values. `sinkSequentialLoops()` classifies loops as parallel or sequential from dependence components, computes a stable permutation, validates it, and applies it.

The generalized `tile()` path stripmines a loop by scaling its step, creates inner loops under one or more target loops with min/max-style augmented bounds, moves target bodies under those inner loops, and remaps IV uses. This primitive explicitly relies on callers for legality and structural correctness.

Data-copy generation walks a block range to collect affine load/store memory regions, unions per-memref read/write regions, optionally overapproximates to full static memrefs, chooses hoistable copy placement, allocates fast-memory buffers, emits pointwise copy nests or DMA start/wait operations, rewrites original memref uses to the fast buffer with index remapping, inserts deallocations, and warns if requested fast-memory capacity is exceeded.

Full-tile separation builds a full-tile clone with constant-difference bounds, creates an affine-if guard that distinguishes full tiles from partial tiles, moves the full-tile nest to the then block, and moves the original partial nest to the else block.

## Dependencies

This file depends on:

- Affine analysis and utilities: trip-count queries, index-set extraction, dependence components, loop parallelism, slice/region analysis, affine map composition and canonicalization.
- Affine IR: loops, affine loads/stores, affine apply/min/if, DMA start/wait, affine yield.
- MemRef dialect: allocation and deallocation for generated fast buffers and DMA tags.
- SCF dialect: processor mapping for `scf::ForOp`.
- Func dialect: top-level insertion points for constants and allocations.
- Transform utilities: greedy pattern driver, replacement helpers, memref-use rewriting.
- Presburger constraints: hyper-rectangular checks, full-tile guards, memory-region bounds.
- LLVM ADT and debug helpers.

## Integration Points

Most functions are exported through `mlir/Dialect/Affine/LoopUtils.h` and are consumed by affine transformation passes. Loop fusion utilities call `promoteIfSingleIteration()`, while affine data-copy passes rely on `affineDataCopyGenerate()`.

The generated copy code integrates Affine, MemRef, and optional DMA operations. The tiling and coalescing utilities integrate with canonicalization by composing affine maps and removing duplicate expressions when creating new loops.

The processor mapping helper bridges affine expression construction with `scf::ForOp`, making this file a small integration point between Affine utilities and SCF loop distribution.

## Risks

Many transformations assume strict structural preconditions. Perfect-nest tiling requires perfect nesting and hyper-rectangular index sets. Coalescing requires normalized loops with step one and lower bound zero. Full-tile separation currently expects unit stride. Violating these assumptions typically returns failure, but some lower-level helpers use assertions.

Cleanup-loop generation for unroll and unroll-and-jam is limited when lower or upper bounds have multiple results. Non-divisible trip counts with max/min-style bounds can fail.

Unroll-and-jam has complex iter-arg and reduction-result handling. Unsupported reductions, inner bounds defined inside the unrolled loop, or incorrect jam block collection can affect SSA value threading.

Block-splicing transformations such as interchange, permutation, stripmine-sink, and coalescing are efficient but sensitive to dominance, region ownership, and terminator placement. Some helpers explicitly leave legality to callers.

Data-copy generation supports only identity-layout, non-zero-ranked memrefs with constant bounding region sizes. Dynamic full-memref fallback is not supported. DMA generation supports at most one stride level. Overapproximation to full static memrefs can increase buffer size substantially.

The fast-memory capacity check emits a warning after generation rather than preventing the transformation. Callers must decide whether that warning is acceptable.

## Test/build signals

Build coverage comes from the `MLIRAffineUtils` target and downstream affine transformation passes.

Useful test signals include:

- Single-iteration promotion with IV replacement, iter args, and yielded results.
- Static and parametric tiling of hyper-rectangular perfect nests, including boundary tiles.
- Unroll and unroll-and-jam with divisible and non-divisible trip counts, cleanup loops, iter args, and reductions.
- Loop interchange/permutation legality with positive, zero, and negative dependence components.
- Stripmine-sink tiling of imperfect nests where caller-provided targets are valid.
- Coalescing normalized perfect nests and rejecting non-normalized loops.
- Data-copy generation for read and write regions, copy hoisting, pointwise copies, DMA copies, capacity warnings, and unsupported layout/rank/dynamic-region cases.
- Full-tile separation producing an `affine.if` with full-tile then branch and partial-tile else branch.

Debug output uses `DEBUG_TYPE "loop-utils"`, so `-debug-only=loop-utils` is useful for diagnosing rejected transformations and generated copy placement.
