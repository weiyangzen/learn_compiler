# Research: sources/llvm-project/mlir/lib/Dialect/Vector/IR/VectorOps.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a205a225f90_0001: lines 1-6540
- chunk_fb3a0d862e23_0002: lines 6541-8426

## Synthesized Findings

### chunk_6a205a225f90_0001 lines 1-6540

# Chunk Research: chunk_6a205a225f90_0001

Source: `sources/llvm-project/mlir/lib/Dialect/Vector/IR/VectorOps.cpp`
Line range: 1-6540

## Scope

This chunk contains the beginning and majority of MLIR Vector dialect operation
implementation code. It starts with file includes, Vector dialect registration,
shared helper routines, then implements verification, parsing/printing, folding,
canonicalization, memory effects, and maskability for many Vector dialect ops.
The chunk ends at line 6540 in the middle of `ScatterFolder::matchAndRewrite`,
so the scatter canonicalization and all later ops are cross-chunk continuations.

## APIs And Operations Covered

- Dialect-level APIs:
  - `VectorDialect::initialize`
  - `VectorDialect::materializeConstant`
  - `VectorInlinerInterface`
  - `buildTerminatedBody`
  - vector subscript attribute/type helpers
- Shared vector transfer helpers:
  - `getTransferMinorIdentityMap`
  - `inferTransferOpMaskType`
  - `verifyTransferOp`
  - `verifyPermutationMap`
  - `printTransferAttrs`
  - transfer in-bounds, full-mask, size-1-permutation-map folds
  - RAW/WAR/WAW transfer value checks
- Shared utility helpers:
  - `getMaskFormat`
  - `isSupportedCombiningKind`
  - `getEffectiveVectorRankForXferOp`
  - `incSlicePosition`
  - `vector::getAsIntegers`
  - `vector::getAsValues`
  - `vector::getConstantVscaleMultiplier`
  - numeric attribute conversion for constant folding
  - integer-array verification helpers for slice attrs
- Operation implementations in this chunk:
  - `MultiDimReductionOp`
  - `ReductionOp`
  - `ContractionOp`
  - `ExtractOp`
  - `FMAOp`
  - `ToElementsOp`
  - `FromElementsOp`
  - `BroadcastOp`
  - `ShuffleOp`
  - `InsertOp`
  - `InsertStridedSliceOp`
  - `OuterProductOp`
  - `ExtractStridedSliceOp`
  - `TransferReadOp`
  - `TransferWriteOp`
  - `LoadOp`
  - `StoreOp`
  - `MaskedLoadOp`
  - `MaskedStoreOp`
  - `GatherOp`
  - `ScatterOp::verify` and the start of `ScatterFolder`

## Dialect Initialization And Shared State

`VectorDialect::initialize` registers generated attributes and operations from
the included `.inc` files, installs the inliner interface, and declares promised
interfaces for memory access, bufferization, subset extraction/insertion, and
LLVM conversion. The dialect materializes normal constants via
`arith::ConstantOp`, but forwards UB poison materialization to the owning UB
dialect.

The file relies heavily on generated declarations from:

- `mlir/Dialect/Vector/IR/VectorDialect.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorEnums.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorAttributes.cpp.inc`
- `mlir/Dialect/Vector/IR/VectorOps.cpp.inc`

State is mostly encoded in operation attributes and operands, not global mutable
state. Important local state conventions include:

- `MaskFormat` classifies masks as all-true, all-false, or unknown by inspecting
  dense i1 constants, `vector.constant_mask`, and partially `vector.create_mask`.
- `kPoisonIndex` on extract/insert/shuffle positions denotes poison semantics.
- Transfer ops use `permutation_map` and `in_bounds` attributes as the central
  state for indexing, masking, and out-of-bounds reasoning.
- Slice ops store offsets/sizes/strides as integer array attributes.
- Canonicalizers often mutate an op in place when the fold is a pure attribute or
  operand simplification.

## Control Flow Summary

Most operation sections follow a common pattern:

1. Builders set default attributes, inferred result types, optional masks, and
   default maps.
2. Parsers/printers preserve custom assembly forms while filling missing default
   attributes.
3. Verifiers enforce type, rank, shape, map, mask, and attribute invariants.
4. Folders handle local simplifications, constants, poison, cast sinking, and
   obvious identity cases.
5. Canonicalization pattern sets register larger use-def rewrites.
6. Memory operations expose effects and cast bubbling where applicable.

The control flow for transfer reads/writes is more involved. Builders and parsers
compute default minor-identity maps and false `in_bounds` arrays. Verification
delegates shared checks to `verifyTransferOp`, then op-specific checks handle
padding, write broadcast dimensions, and permutation map validity. Folding then
tries tensor SSA forwarding, in-bounds inference, all-true mask removal,
size-one map normalization, and memref/tensor cast folding.

## Operation Notes

### Reductions And Contractions

`MultiDimReductionOp` verifies that unreduced dimensions form the destination
type, with scalar result fallback when all dimensions are reduced. It elides
reductions over unit-sized reduced dimensions, preserving masks by shape-casting
or extracting the mask and using `makeArithReduction`.

`ReductionOp` accepts only rank 0 or 1 source vectors and checks that the
combining kind is valid for the element type. It maps `arith::AtomicRMWKind` to
vector reduction operations and elides single-element reductions.

`ContractionOp` has custom build/parse/print logic. Verification checks:

- exactly three indexing maps
- symbol-free projected permutation maps
- map input/output counts against iterator count and operand rank
- at least one contracting dimension
- well-formed contracting and batch dimension maps
- accumulator/result shape inferred from LHS/RHS maps
- supported combining kind
- delayed `IndexingMapOpInterface::verifyImpl`

Canonicalization folds `arith.addi/addf(vector.contract(... zero acc), x)` into
a cloned `vector.contract` using `x` as accumulator.

### Extract, Insert, Shuffle, Broadcast, Elements

`ExtractOp` supports static and dynamic positions. It rejects 0-D vector result
types, validates dynamic/static marker consistency, accepts poison indices, and
has many folds:

- empty-position identity
- poison source or poison index
- dense constant extraction
- extract-of-extract position concatenation
- extract through insert/transpose chains
- extract from broadcast, shuffle, shape_cast, extract_strided_slice,
  insert_strided_slice chains, and from_elements

Canonicalizers rewrite extract from broadcast/masks, extract to shape_cast,
shape_cast-related extraction, from_elements subvector extraction, and
insert-unit-dim cases.

`ToElementsOp` folds `to_elements(from_elements)`, moves through shape_cast, and
folds scalar broadcasts. Its canonicalizer expands vector-source broadcasts by
creating `to_elements` of the source and remapping each destination element via
broadcast index rules.

`FromElementsOp` folds exact `from_elements(to_elements(x))`, folds all-constant
operands into a dense attribute, rewrites identical elements as a broadcast, and
recognizes contiguous scalar extracts as an extract plus shape_cast.

`BroadcastOp` verifies scalar or vector broadcasting, including scalable-dim
compatibility. It folds identity, broadcast of compatible shape_cast, scalar and
splat constants, and poison. Canonicalizers remove nested broadcasts and rewrite
same-element-count broadcasts to shape_cast. `createOrFoldBroadcastOp` supports
non-leading broadcast dimensions by building a legal leading broadcast then
optionally transposing.

`ShuffleOp` verifies rank compatibility, trailing dimension compatibility, mask
length, and mask index range including poison. It folds identity masks, poison
operands, all-poison inputs, and constant 1-D input masks. Canonicalizers handle
0-D shuffles as broadcast, splat shuffles as broadcast, interleave masks as
`vector.interleave`, and unused operands/results as UB poison.

`InsertOp` validates source/destination rank relationships and static/dynamic
positions. It folds empty-position full-vector insert, constant dynamic indices,
repeated inserts at the same position, poison indices, and dense destination
constant insertion. Canonicalizers rewrite same-element-count vector insert to
broadcast, splat insert to broadcast, and fully initialized insert chains to
`vector.from_elements`.

### Strided Slices And Outer Product

`InsertStridedSliceOp` verifies offset/stride ranks, source rank <= destination
rank, offset/shape bounds, currently unit strides only, and scalable-dim
compatibility. Folds same-type insert to the source. Canonicalizers remove
splat-like no-op insertion, insert(extract(dst), dst), and constant insertion
into dense vector constants.

`ExtractStridedSliceOp` infers result shape from prefix sizes plus remaining
source dims, verifies array ranks/ranges, checks scalable sizes, folds identity,
folds through insert_strided_slice chains, and folds splat/non-splat dense
constants. Canonicalizers combine nested slices, rewrite slices of masks,
distribute slices through broadcasts, rewrite splat-like slices as broadcasts,
and rewrite contiguous slices to extract plus shape_cast.

`OuterProductOp` has custom parse/print. It supports vector-vector outer product
and vector-scalar AXPY style operation, verifies rank/result shape, scalable dim
restrictions, accumulator/result match, and supported combining kind. It provides
the expected mask type as result-shaped i1 vector.

### Transfer, Load/Store, Masked Memory, Gather/Scatter

`TransferReadOp` builders default padding to `ub.poison` and default maps to
minor identity. Parser resolves optional mask using `inferTransferOpMaskType`.
Verification enforces shaped source, index count, source/vector/padding element
compatibility, no masks for vector element types, mask type equality, in-bounds
rank, and projected permutation semantics. Folds include tensor RAW forwarding,
in-bounds inference, all-true mask removal, size-1 map normalization,
memref/tensor cast folding. It reports memory read effects only for memrefs,
is speculatable for tensor semantics, and can bubble down memory-space casts.
The canonicalizer can rewrite read-after-write with different permutation maps
into broadcast plus transpose when tensor semantics and chunk equality prove it.

`TransferWriteOp` builders infer tensor result type for ranked tensors and
default maps/in-bounds. Parser resolves optional mask similarly to read.
Verification rejects broadcast dims, checks shaped destination, index count,
mask type, and projected permutation semantics. Folds include full-tensor
read-init-write identity, write-after-read identity, in-bounds inference,
all-true mask removal, size-1 map normalization, and memref cast folding. It
reports memory write effects for memrefs, is speculatable for tensor semantics,
and can bubble down memory-space casts. Canonicalizers implement WAW chain
cleanup and a tensor slice/transfer_write swap that improves in-place
bufferization when a full slice is overwritten.

`LoadOp` and `StoreOp` verify memref layout, rank, index count, vector memref
element compatibility, and scalar element compatibility. They fold memref casts,
report unroll shapes, and support memory-space cast bubbling. The layout helper
allows scalar-equivalent vectors without last-dim unit stride but otherwise
requires the most minor memref dimension to have unit stride.

`MaskedLoadOp` and `MaskedStoreOp` verify element types, index count, and mask
shape equality. Canonicalizers use `getMaskFormat`: all-true masked load/store
becomes unmasked load/store, all-false load returns pass-through, and all-false
store erases the op. Both fold memref casts and bubble memory-space casts.

`GatherOp` verifies memref/tensor base, element types, offset count, index/mask
shape equality, pass-through type, and memref-only alignment. It exposes the
expected mask type and unroll shape. Canonicalizers replace all-false gather
with pass-through and rewrite fixed 1-D zero-based contiguous gathers to
`vector.maskedload`.

`ScatterOp::verify` is fully present: it checks memref/tensor base, element
types, offset count, index/mask/value shape equality, and memref-only alignment.
The chunk ends inside `ScatterFolder::matchAndRewrite`, so scatter folding and
canonicalizer registration are unresolved in this chunk.

## Dependencies

Key MLIR dependencies visible in this chunk:

- Affine maps and expressions for contraction and transfer permutation logic.
- Arith ops/constants and fast-math attributes for reductions and canonicalized
  arithmetic.
- MemRef and Tensor dialect helpers for cast folding and slice transfer swaps.
- UB dialect poison matching/materialization for poison constants and poison
  index semantics.
- Bufferization, subset, memory-access, value-bounds, and conversion interfaces
  declared on vector ops.
- `DataLayout::closest` for bitwidth checks in transfer verification.
- `ValueBoundsConstraintSet` and affine constant-delta computation for transfer
  disjointness with dynamic indices.
- Indexing utilities such as `linearize`, `delinearize`, `computeStrides`,
  `applyPermutationMap`, and `invertPermutationVector`.

## Risks And Edge Cases

- Many folds intentionally skip dynamic positions, scalable vectors, 0-D vector
  cases, non-unit strides, masks, or vector element source types. These are
  correctness-preserving limitations but are easy future extension points.
- Several folders mutate operations in place. Incorrect operand reconstruction
  for dynamic/static position folding could desynchronize `static_position` and
  `dynamic_position`; `ExtractOp::verify` explicitly guards this.
- Dense constant folding is capped or restricted in some places to avoid IR size
  explosions, but extract/from_elements folds can still materialize many
  constants when applied repeatedly.
- Poison handling is partial. Some folds return whole-op poison for poison
  indices, while shuffle constant folding uses a non-poison element placeholder
  for poison mask lanes because partial poison vectors are not supported.
- Transfer disjointness is conservative for dynamic indices unless bounds
  analysis is enabled. Incorrect disjointness would create unsafe RAW/WAW folds.
- Transfer verification for vector element types uses minor 1-D bitwidth
  divisibility. This depends on `DataLayout` and vector shape assumptions.
- `foldTransferInBoundsAttribute` has TODOs for 0-D transfers and conservative
  bounds inference.
- `TransferReadAfterWriteToBroadcast` assumes equal transfer chunks and bails on
  unused dims in the composed map; extensions here need careful permutation and
  broadcast reasoning.
- `SwapExtractSliceOfTransferWrite` requires full overwrite, matching slice
  sizes, zero offsets in the original transfer/extract, static vector shape, and
  unit strides. Relaxing these conditions risks changing tensor SSA semantics.
- The source has small spelling/comment issues visible in this chunk
  (`IteratyType`, `Cheeck`, `patialoverlap`, `TranferWriteOp`), but they are not
  behavioral.

## Unresolved Cross-Chunk References

- The chunk stops at line 6540 inside `ScatterFolder::matchAndRewrite`; the
  behavior for all-false scatter masks, contiguous scatter rewriting, scatter
  canonicalizer registration, and scatter cast bubbling continues after this
  chunk.
- Later sections listed by the section scan but outside this chunk include
  `ExpandLoadOp`, `CompressStoreOp`, `ShapeCastOp`, `BitCastOp`, `TypeCastOp`,
  `TransposeOp`, `ConstantMaskOp`, `CreateMaskOp`, `MaskOp`, `ScanOp`,
  `StepOp`, `InterleaveOp`, and `DeinterleaveOp`.
- Several helpers referenced here are declared/generated outside this chunk,
  including operation classes, attr names, interface methods, generated enum
  attributes, and methods like `hasOutOfBoundsDim`, `getTransferRank`,
  `getTransferChunkAccessed`, `hasPureTensorSemantics`,
  `hasPureBufferSemantics`, `getInBoundsValues`, and maskable op plumbing.
- `makeArithReduction`, `populateVectorToVectorCanonicalizationPatterns`,
  mask-region helpers, and remaining mask/step/interleave implementations are
  referenced or conceptually connected but live after this chunk.


### chunk_fb3a0d862e23_0002 lines 6541-8426

# Chunk Research: chunk_fb3a0d862e23_0002

Source: `sources/llvm-project/mlir/lib/Dialect/Vector/IR/VectorOps.cpp`
Line range: 6541-8426

## Scope

This chunk covers the tail of `ScatterOp` canonicalization and then implements verification, folding, canonicalization, builders, parsing/printing, unroll shape hooks, range inference, and helper utilities for many late `vector` dialect ops: expand/compress memory ops, shape/bit/type casts, transpose, masks, scan, reductions, step, masking utilities, interleave/deinterleave, and final TableGen include points.

## APIs and Entry Points

- `ScatterOp::getCanonicalizationPatterns` registers `ScatterFolder` and `FoldContiguousScatter`; `ScatterOp::bubbleDownCasts` delegates base operand memory-space cast bubbling to `mlir::detail::bubbleDownInPlaceMemorySpaceCastImpl`.
- `ExpandLoadOp::verify`, `getCanonicalizationPatterns`, and `bubbleDownCasts` validate element/index/mask/pass-through types, fold all-true masks to `vector.load`, fold all-false masks to `pass_thru`, and bubble base casts through the result.
- `CompressStoreOp::verify`, `getCanonicalizationPatterns`, and `bubbleDownCasts` validate element/index/mask types, fold all-true masks to `vector.store`, fold all-false masks by erasing the op, and bubble base casts without results.
- `ShapeCastOp` supplies range propagation, unroll shape, verifier, folder, and canonicalization patterns for casts through masks, broadcasts, and `from_elements`.
- `BitCastOp` verifies rank/dimension and bitwidth compatibility under `DataLayout`, folds no-op and chained bitcasts, and handles limited splat constant widening cases.
- `TypeCastOp` builds and verifies the canonical memref-of-vector reinterpretation shape, preserving scalar element type, concatenated shape, identity layout, and memory space.
- `TransposeOp` builds result types from permutations, folds splats/poison/order-preserving identities, verifies permutations, exposes unroll/range hooks, and registers several transpose-specific canonicalizers.
- `ConstantMaskOp` provides all-true/all-false builder support, verifier, `isAllOnesMask`, and folds constant masks to boolean splats when possible.
- `CreateMaskOp` provides a mixed `OpFoldResult` builder, verifier, and canonicalizer that converts static or vscale-derived masks into `ConstantMaskOp`.
- `MaskOp` implements builders, parser, printer, terminator insertion, verifier, fold, canonicalizer, and `MaskingOpInterface` accessors.
- `ScanOp::verify` checks scan dimension, initial value rank/shape, and reduction kind/type compatibility.
- `populateVectorToVectorCanonicalizationPatterns` registers a cross-op subset of vector-to-vector canonicalization patterns.
- `makeArithReduction` lowers `CombiningKind` to the corresponding `arith` op and applies `selectPassthru`.
- `StepOp` supplies range inference and a comparison canonicalizer for provably uniform comparisons against constants.
- `createMaskOpRegion`, `maskOperation`, and `selectPassthru` are helper APIs for wrapping maskable operations and threading pass-through values.
- `InterleaveOp` and `DeinterleaveOp` expose unroll shapes; `InterleaveOp` also folds an interleave/deinterleave round trip.
- The chunk ends by including generated vector attribute and op method definitions via `VectorAttributes.cpp.inc` and `VectorOps.cpp.inc`.

## Control Flow

- Scatter handling begins mid-pattern. The visible `ScatterFolder` branch checks the base shaped type, classifies memref versus ranked tensor, and only folds all-false masks: memref scatters are erased because they have no result, while tensor scatters are replaced by the original base tensor. All-true and unknown masks fail. `FoldContiguousScatter` then rewrites memref-only scatters with zero-based contiguous indices to `MaskedStoreOp`.
- Expand/compress canonicalization is mask-format driven. All-true masks drop the mask abstraction by emitting ordinary load/store operations; all-false masks replace a load-like op with pass-through data or erase a store-like op.
- Shape cast folding first handles no-ops, then collapses nested `shape_cast`, then bypasses order-preserving transposes by mutating the operand to the transpose input, then returns the original broadcast source when source/result types match, then reshapes dense constants or propagates poison.
- Shape-cast canonicalization contains three rewrite patterns: dropping trailing non-scalable unit dimensions from `create_mask` or `constant_mask`; replacing `shape_cast(broadcast(x))` with a direct broadcast if broadcastability and stretching semantics are preserved; and recreating `from_elements` with the shape-cast result type.
- Bitcast folding is deliberately narrow. It collapses no-op and nested bitcasts, then only rewrites splat dense constants for selected widening cases: `f16` splat patterns into `f32`, and integer splat values into wider integer element types by duplicating the lower-width pattern.
- Transpose folding and canonicalization are layered. The fold handles splat constants, poison, and identity/order-preserving cases. Rewrite patterns compose adjacent transposes, convert splat-like transposes to broadcasts, transpose mask operands or constant mask dimensions, absorb order-preserving transpose through shape casts, permute `from_elements` operands using inverse permutation plus linearization helpers, and fold transpose of broadcast only when the permutation stays local to broadcast-equivalent groups.
- Mask operations parse as a mask operand, optional pass-through operand, a single region, optional attributes, and mask/result types. `ensureTerminator` inserts `vector.yield` for empty bodies or single non-terminated maskable operations. Verification then enforces one masked op plus terminator, `MaskableOpInterface`, result/yield consistency, at most one vector result, expected mask type, and pass-through support/type consistency.
- `MaskOp::fold` first removes empty masks without pass-through by forwarding yielded values. If the mask is all true and there is a maskable op, it moves the masked op before the `vector.mask`, drops its uses, and forwards the moved op results. Empty masks with pass-through require the canonicalizer because they create `arith.select`.
- `CreateMaskFolder` walks operands dimension-by-dimension, accepting constant integers or constant vscale multipliers where legal, clamps dimensions into bounds, normalizes any zero dimension to an all-zero mask, and replaces the dynamic mask with `ConstantMaskOp`.
- `StepCompareFolder` walks all uses of a `vector.step`, finds `arith.cmpi` users where step is operand 0 and operand 1 is a constant, proves certain unsigned/equality predicates are uniform over the finite step range, creates a boolean dense constant after the compare, and replaces the compare.

## State and Data Model

- Most state is encoded in operation operands, results, types, attributes, and regions; this chunk does not introduce persistent global state.
- Rewriters mutate IR by replacing, erasing, or moving operations. Notable in-place changes include `ShapeCastOp::fold` calling `setOperand` for nested shape-casts and order-preserving transposes, and `MaskOp::fold` moving the masked operation out of its region.
- Shape and mask reasoning is primarily based on `VectorType` rank, static shape, scalable dimension flags, element types, and mask dimension sizes.
- `TypeCastOp` uses a derived "concatenated shape" model from memref dimensions plus nested vector element dimensions.
- `BitCastOp` depends on `DataLayout::closest(*this)` to compute source/result element bit widths, so verification can be data-layout sensitive.
- Region state for `MaskOp` is constrained to a single block with either only `vector.yield` or one maskable operation followed by `vector.yield`.

## Dependencies

- Internal helpers and APIs visible by use include `verifyElementTypesMatch`, `getMaskFormat`, `isZeroBasedContiguousSeq`, `isBroadcastableTo`, `getScalarSplatSource`, `computeStrides`, `delinearize`, `linearize`, `getConstantIntValue`, `getConstantVscaleMultiplier`, `isSupportedCombiningKind`, `stringifyCombiningKind`, and `mlir::detail::bubbleDownInPlaceMemorySpaceCastImpl`.
- The chunk depends on MLIR IR infrastructure: `OpBuilder`, `OperationState`, `PatternRewriter`, `RewritePatternSet`, `OpAsmParser`, `OpAsmPrinter`, `Region`, `Block`, `Value`, `TypeRange`, `OpFoldResult`, `DenseElementsAttr`, `SplatElementsAttr`, and `DataLayout`.
- Dialect dependencies include `vector` ops/interfaces (`LoadOp`, `StoreOp`, `MaskedStoreOp`, `BroadcastOp`, `CreateMaskOp`, `ConstantMaskOp`, `YieldOp`, `MaskableOpInterface`), `arith` ops (`SelectOp`, arithmetic/reduction ops, `CmpIOp`, `ConstantOp`, `ConstantIndexOp`), `ub` poison matching/attrs, and shaped types (`MemRefType`, `RankedTensorType`, `VectorType`).
- Several patterns registered in `populateVectorToVectorCanonicalizationPatterns` are defined outside this chunk or only partially visible here: `MaskedLoadFolder`, `MaskedStoreFolder`, `GatherFolder`, `ScatterFolder`, and `StridedSliceConstantMaskFolder`.

## Risks and Edge Cases

- The chunk starts inside `ScatterFolder`; correctness of the all-true/unknown behavior and all-false tensor replacement depends on preceding pattern context outside this range.
- `FoldContiguousScatter` is memref-only because `MaskedStoreOp` has no tensor base support; tensor scatter canonicalization remains intentionally unavailable for contiguous offsets.
- Shape-cast mask folding only drops trailing non-scalable unit dimensions and requires dropped `create_mask` operands or `constant_mask` sizes to be exactly one. A TODO notes lack of 0-D vector support in `trimTrailingOneDims`.
- The loops that scan dropped trailing mask dimensions use unsigned `size_t` countdowns. They are guarded by nonzero drop counts and expected rank relationships, but remain sensitive to malformed size assumptions.
- Broadcast canonicalization explicitly avoids changing between duplication and stretching semantics by comparing stretching factors; this is tied to a referenced upstream issue and is a high-value invariant for future edits.
- `TransposeOp::verify` checks rank, permutation range/duplicates, and dimension sizes, but does not visibly compare scalable dimension flags for the result against the source permutation in this chunk.
- `FoldTransposeBroadcast` relies on local group checks plus an assert that direct broadcastability holds. In non-assert builds, any missed case would proceed to create a broadcast.
- `MaskOp::fold` calls `dropAllUses()` on the maskable op before moving it out. This is safe only under the expected fold replacement flow; changes around region users/yields need care.
- `CanonializeEmptyMaskOp` only handles pass-through empty masks whose result types are vectors with the same shape as the mask, because `arith.select` with vector condition requires matching vector shapes.
- `StepCompareFolder` uses `getNumElements()` and skips scalable range inference elsewhere; scalable step comparisons require caution because element counts may not model runtime scalable lanes in all contexts.
- `makeArithReduction` uses asserts or `llvm_unreachable` for invalid type/kind combinations; callers must pre-validate reduction kind and element types, as `ScanOp::verify` does for scan ops.

## Unresolved Cross-Chunk References

- Definitions for the beginning of `ScatterFolder`, `GatherFolder`, masked load/store folders, strided slice mask folding, and helper mask-format logic are outside or only partially visible in this chunk.
- Operation declarations, traits, interfaces, accessors, and generated methods come from TableGen definitions and the included generated files at the end of this source.
- The exact contracts of `MaskableOpInterface::getExpectedMaskType`, `supportsPassthru`, and the vector op ODS definitions must be checked outside this chunk for full API guarantees.
- Helper utilities such as `verifyElementTypesMatch`, `getConstantVscaleMultiplier`, `computeStrides`, `linearize`, `delinearize`, `getScalarSplatSource`, and `bubbleDownInPlaceMemorySpaceCastImpl` are referenced but not defined in the requested range.

