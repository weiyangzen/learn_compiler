# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgOps.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_014f7a37a6d9_0001: lines 1-6558
- chunk_89f462d78c4a_0002: lines 6559-6795

## Synthesized Findings

### chunk_014f7a37a6d9_0001 lines 1-6558

# Chunk Research: chunk_014f7a37a6d9_0001

Source: `sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgOps.cpp`
Line range: 1-6558

## Scope

This chunk covers almost all of `LinalgOps.cpp`: shared helpers, named structured-op parsing/printing/region builders, canonicalization and folding for core Linalg ops, tiling/reification for Softmax and Winograd transforms, extended matmul semantics, elementwise semantics, and most of Pack/UnPack. The chunk ends inside `FoldTensorCastUnPackOp::matchAndRewrite`, so the final rewrite body and the file-level dialect hooks are outside this chunk.

## APIs And Entry Points

- General shape/slice helpers:
  - `getDimValue`, `linalg::createOrFoldDimOp`, and `linalg::createFoldedDimOp` select static index attrs or `tensor.dim`/`memref.dim`.
  - `getSlice` dispatches to `tensor.extract_slice` or `memref.subview`.
  - `getScalarConstantAttrFromDenseSplat` recognizes dense splat constants for broadcast/transpose folding.
- Structured op construction and assembly:
  - `fillStructuredOpRegion`, `buildStructuredOp`, `buildMatmulOp`, `buildBatchMatmulOp`, and `buildBatchReduceMatmulOp` populate operands, result tensor types, `operandSegmentSizes`, `indexing_maps`, and generated regions.
  - `parseCommonStructuredOpParts`, `printCommonStructuredOpParts`, `parseNamedStructuredOp`, and `printNamedStructuredOp` define common custom syntax for `ins`, `outs`, optional properties/attributes, region construction, and result types.
  - `parseDstStyleOp` is the shared parser for destination-style ops such as `map`, `reduce`, `transpose`, and `broadcast`.
- Generated-region support:
  - `RegionBuilderHelper` exposes unary, binary, ternary, cast, constant, index, and yield builders used by generated named structured ops and manually implemented named ops.
  - It maps Linalg DSL functions to `arith`, `math`, and `complex` ops and handles signed/unsigned scalar conversion through `convertScalarToDtype`.
- Op families implemented in this chunk:
  - `CopyOp`, `FillOp`, `GenericOp`, `MapOp`, `ReduceOp`, `TransposeOp`, `BroadcastOp`, `YieldOp`, `IndexOp`.
  - Named/generated include points for `LinalgNamedStructuredOps.yamlgen.cpp.inc`, `LinalgOps.cpp.inc`, `LinalgStructuredOps.cpp.inc`, and `LinalgRelayoutOps.cpp.inc`.
  - Utility APIs `extractOrIdentityMap`, `makeAffineDimExprs`, `concat`, `generateLibraryCallName`.
  - Interface rewrite patterns `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `InferStaticShapeOfOperands`.
  - `SoftmaxOp`, `WinogradFilterTransformOp`, `WinogradInputTransformOp`, `WinogradOutputTransformOp`.
  - `MatmulOp`, transpose variants, batch transpose variants, `ContractOp`, `BatchMatmulOp`, `ElementwiseOp`.
  - Pack/UnPack common APIs plus `PackOp` and most of `UnPackOp`.

## Control Flow

- Builders derive result tensor types from destination operands when explicit result types are omitted, then create a region with scalar block arguments matching input and output element types.
- Parsers first collect operands/types/attributes, resolve operands, set segment-size attributes or properties, then either synthesize a generated region or parse an explicit region.
- Printers usually elide structural attributes (`operandSegmentSizes`, memoized maps, default maps, dimensions/permutation attributes) and print compact short forms when possible.
- `RegionBuilderHelper` is a dispatch layer:
  - Unary functions require floating-point values and build `math` or floating `arith` ops.
  - Binary functions choose complex, float, integer, or bool-specific ops. Unsupported bool division/subtraction and invalid unsigned ops either diagnose or assert depending on `emitError`.
  - Type functions lower to scalar conversion.
- Canonicalizers and folders are pattern-driven:
  - `CopyOp` removes self copies.
  - `FillOp` folds through reshape, pad, insert-slice/pad, extract, pack, copy, transpose, and concat.
  - `GenericOp`/`BroadcastOp` use identity erasure patterns.
  - `TransposeOp` folds identity/single-dim permutations, transpose chains, splat constants, and transpose-after-broadcast into broadcast-after-transpose.
  - Linalg-wide patterns erase dead memref zero-extent ops, fold tensor casts through producers/consumers, and infer static operand/result shapes from indexing maps.
- Tiling flow:
  - `SoftmaxOp` creates slices for input/output, clones the op for the tile, and maps result tile positions one-to-one.
  - Winograd transform ops compute iteration domains from relevant input/output dimensions, map result tile offsets/sizes through fixed Winograd alpha/tile formulas, then clone tiled ops over extracted slices.
- Decomposition flow:
  - `SoftmaxOp::decomposeOperation` emits max reduction, subtract+exp, sum reduction, and division using helper-created `linalg.generic` ops.
- Matmul/control semantics:
  - Default maps are created from bound affine dims.
  - Custom map verification checks result-expression subsets, broadcast shape intent, batch/output dim validity, and transpose-like default-map variants.
  - Region builders cast lhs/rhs to accumulator type, multiply, add to accumulator, and yield.
- Pack/UnPack flow:
  - Parsers collect source, optional padding for pack, optional outer permutation, inner dim positions, mixed static/dynamic tiles, destination, types, segment sizes, and tensor result type when not memref.
  - Common verification checks ranked source/dest, pure tensor or pure buffer semantics, result count, nonzero tiles, valid unique/in-range positions, rank relation, inner tile consistency, and compatible inferred packed shape.
  - Pack verification additionally checks padding value type and requires padding when static divisibility cannot prove full tiles.
  - Canonicalizers fold inverse pack/unpack pairs, drop unnecessary padding, push static casts into source/destination/result types, fold constants by reshaping dense attributes, and fold tensor casts into consumers.
  - UnPack also folds destination-style result destinations back to original init operands and can absorb compatible `tensor.extract_slice` into its destination.

## State And Data Model

- The primary persistent IR state managed here is encoded in operands, result types, regions, and attributes:
  - `operandSegmentSizes` partitions destination-style input/output/padding/tile operands.
  - `indexing_maps`, `iterator_types`, `dimensions`, `permutation`, `kind`, `cast`, `inner_dims_pos`, `outer_dims_perm`, and `static_inner_tiles` drive verification and region construction.
  - Tensor results are present for pure tensor destination-style ops; pure buffer variants produce no results.
- Shape state is represented as `ShapedType` static dimensions, `OpFoldResult` mixed values/attrs, and dynamic `tensor.dim`/`memref.dim` operations.
- Memory-effect state distinguishes tensor value semantics from memref buffer semantics:
  - Pure tensor ops are generally recursively speculatable and have no memory effects.
  - Buffer destination-style ops read inputs, may read inits if payload uses init values, and write output buffers.
  - Pack/UnPack memref variants read source and read/write dest.
- Pack/UnPack maintain a compact tiling state:
  - `inner_dims_pos` identifies original dimensions being tiled.
  - mixed tile sizes are split across `inner_tiles` dynamic operands and `static_inner_tiles`.
  - `outer_dims_perm` optionally permutes the outer packed dimensions.
  - packed shape equals outer shape plus inner tile dimensions; unpacked shape is recovered by multiplying tiled outer dims by tiles and applying inverse outer permutation.

## Dependencies

- MLIR dialect dependencies: Affine, Arith, Complex, Math, MemRef, SparseTensor, Tensor, and Linalg tablegen/generated includes.
- MLIR utility/interface dependencies: indexing utilities, reshape/static-value/verification utilities, affine maps/attributes/builders/matchers/op implementation/patterns/type utilities, `InferTypeOpInterface`, and side-effect interfaces.
- LLVM dependencies: dense maps/sets, STL helpers, set operations, small vectors, string sets, type switch, formatting, interleaving, logical result, math extras, and raw streams.
- Important external helper APIs used but not defined in this chunk include `convertScalarToDtype`, `reshapeConstantSource`, `verifyStructuredOpInterface` behavior from interfaces/generated code, `clone`, `tensor::canFoldIntoProducerOp`, `tensor::hasFoldableTensorCastOperand`, `tensor::getUpdatedOperandsAfterCastOpFolding`, `reifyResultShapes`, `verifyCompatibleShape`, `verifyRanksMatch`, `isEqualConstantIntOrValue`, and affine composition helpers.

## Risks And Edge Cases

- Region construction often asserts on unsupported type combinations when no parser diagnostic callback is available; malformed generated calls can crash rather than produce recoverable diagnostics.
- Several helpers assume ranked shaped types after earlier verification. Calling them before verifier guarantees can trigger casts/asserts.
- `parseCommonStructuredOpParts` has backward-compatibility logic for inherent properties versus discardable attributes; mistakes here affect all named structured op assembly.
- `EraseIdentityLinalgOp` requires equal maps and simple yield-only bodies; mixed tensor/buffer semantics are intentionally unsupported.
- Tensor cast folding is block-local to avoid invalid motion across conditional regions, but cloned ops preserve discardable attrs in places where comments note the abstraction is imperfect.
- `SoftmaxOp::reifyResultShapes` uses input static dims for output static dims; this relies on verifier shape compatibility.
- Winograd tiling formulas use fixed dimension index accessors and static alpha assumptions; dynamic spatial shapes are handled selectively, but incorrect output rank/layout would cascade into bad slices.
- Extended matmul map verification only validates a constrained broadcast/transpose interpretation; comments note possible relaxation around K-dimension broadcast inference.
- Pack/UnPack dynamic tiles and dynamic dimensions are conservative:
  - zero static tiles are rejected, but non-constant dynamic tile validity is mostly deferred.
  - pack without padding is rejected only when static reasoning proves partial tiles; dynamic cases can be undefined behavior per verifier comment.
  - `requirePaddingValueStrict` is stricter than normal verifier and treats dynamic evidence as requiring padding.
  - static shape inference avoids tiled dims and only propagates sizes across non-tiled dimensions.
- Memref pack/unpack canonicalizations and folds are explicitly not supported in several paths.
- `UnPackOp::canFoldSliceOp` only allows non-rank-reducing, zero-offset, unit-stride slices and requires enough static evidence to prove the slice trims less than one tile on tiled dims and does not affect untiled dims.

## Unresolved Cross-Chunk References

- The chunk ends at line 6558 in the middle of `FoldTensorCastUnPackOp::matchAndRewrite`; the remainder of that rewrite, its pattern registration, and any following `BatchReduceMatmulOp`/dialect-level hooks are outside this chunk.
- `BatchReduceMatmulOp` is referenced by `buildBatchReduceMatmulOp`, `verifyInputMaps`, `verifyOutputMap`, and `verifyExtendedBatchVariantMatmulSemantic`, but its concrete implementation starts after this chunk.
- Final `LinalgDialect::getCanonicalizationPatterns` and `LinalgDialect::materializeConstant` implementations are outside this chunk, so pattern registration for some local patterns must be confirmed in the next chunk.
- Generated `.inc` files provide many op classes, accessors, generated canonicalizers/folders, and structured interface verification used by this chunk but are not expanded here.
- Tablegen/YAML definitions determine attributes such as `UnaryFn`, `BinaryFn`, `TernaryFn`, `TypeFn`, `ElementwiseKind`, dimension accessors, and op traits; this chunk only shows their C++ use.


### chunk_89f462d78c4a_0002 lines 6559-6795

# Chunk Research: chunk_89f462d78c4a_0002

Source path: `sources/llvm-project/mlir/lib/Dialect/Linalg/IR/LinalgOps.cpp`
Line range: 6559-6795

## Scope

This chunk closes the `FoldTensorCastUnPackOp` rewrite for `tensor.unpack`, implements the C++ hooks for `linalg.batch_reduce_matmul`, and starts the `LinalgDialect` section with canonicalization pattern registration plus constant materialization.

## APIs And Entry Points

- `FoldTensorCastUnPackOp::matchAndRewrite` tail: clones an `UnPackOp` with a more static source operand and updated mixed tile sizes, preserves discardable attributes, and replaces the old op with the new result or a `tensor::CastOp` back to the original result type when needed.
- `BatchReduceMatmulOp::getIteratorTypesArray`: returns four loop iterator types: reduction over batch, parallel M, parallel N, and reduction K.
- `BatchReduceMatmulOp::getDefaultIndexingMaps`: builds default affine maps over `(batch, m, n, k)`:
  - lhs: `(d0, d1, d3)`
  - rhs: `(d0, d3, d2)`
  - output: `(d1, d2)`
- `BatchReduceMatmulOp::isDefaultIndexingMaps`: validates an attribute as exactly three affine maps whose result positions match the defaults above.
- `BatchReduceMatmulOp::getNumRegionArgs`: declares three region arguments, corresponding to lhs scalar, rhs scalar, and accumulator/output scalar.
- `BatchReduceMatmulOp::getLibraryCallName`: delegates to the generic linalg library-call name generator.
- `BatchReduceMatmulOp::hasUserDefinedMaps`: compares explicit indexing maps against defaults to detect broadcast/transpose semantics.
- `BatchReduceMatmulOp::isValidLhsRhsBroadcastMap`: op-specific broadcast validation hook used by shared batch-matmul verification helpers.
- `BatchReduceMatmulOp::regionBuilder`: builds the scalar computation body for the named op.
- `BatchReduceMatmulOp::parse` and `BatchReduceMatmulOp::print`: implement the custom assembly format, including optional explicit `indexing_maps`.
- `BatchReduceMatmulOp::verify`: performs extra verification only when maps differ from defaults.
- `BatchReduceMatmulOp::fold`: forwards to `memref::foldMemRefCast`.
- `BatchReduceMatmulOp::getEffects` and `getSpeculatability`: implement side-effect and speculation hooks through generic linalg helpers.
- `LinalgDialect::getCanonicalizationPatterns`: registers dialect-level canonicalization patterns: `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `FoldTensorCastPackOp`, `FoldTensorCastUnPackOp`, and `InferStaticShapeOfOperands`.
- `LinalgDialect::materializeConstant`: materializes dialect constants as `arith::ConstantOp`.

## Control Flow

The `UnPackOp` cast-folding rewrite reaches this chunk after earlier code has found a foldable `tensor.cast`, computed replacement operand/result types, and recomputed mixed tile sizes. It creates a replacement `UnPackOp`, copies discardable attributes, conditionally inserts a result cast to keep the original result type, replaces the old op, and returns success.

`BatchReduceMatmulOp` default construction is data driven: iterator types and indexing maps define a 4-D iteration space with two reductions. The parser first accepts an optional `indexing_maps = [...]` clause. If omitted, it synthesizes default maps. It then stores the maps as an operation attribute and delegates the rest of named structured op parsing, including operands, results, and region parsing, to `parseNamedStructuredOp`.

The printer computes the default map attributes and emits `indexing_maps` only when the operation maps differ from those defaults. It then calls `printNamedStructuredOp` while eliding segment-size, memoized-indexing-map, and user-facing indexing-map attributes from the generic attribute list.

Verification is intentionally split. A pure default `batch_reduce_matmul` is left to the structured op interface verifier. When maps are user-defined, the verifier iterates all three operand positions and calls the shared `verifyExtendedBatchVariantMatmulSemantic` helper. That helper, defined earlier in the file, dispatches to input-map or output-map checks depending on operand index.

The region builder enforces exactly three block arguments, casts both multiplicands to the accumulator/output type with signed casts, multiplies them, adds the product to the accumulator, and yields the new accumulator value. It returns early if diagnostic-aware helper calls fail.

Side-effect and speculation control flow is shallow: tensor-only forms report no memory effects; non-tensor forms delegate to the generic linalg effect collector. Speculatability is delegated unconditionally to the generic implementation.

## State And Data Model

- `BatchReduceMatmulOp` stores `indexing_maps` as an `ArrayAttr` of three `AffineMapAttr` entries. Defaults are always based on four dimensions ordered as batch, M, N, K.
- Region state is represented by three block arguments. The third argument's type is the target type for signed casts of the lhs and rhs scalar values.
- The op can carry a `cast` attribute at the TableGen level, but this chunk's region builder hardcodes `TypeFn::cast_signed`, matching the default contract visible in the op declaration.
- The fold and memory-effect hooks depend on the operation's operand/result storage mode. Tensor semantics allow no memory effects, while memref semantics are delegated to generic linalg behavior and may fold memref casts.
- The dialect canonicalization pattern set includes rewrite classes defined earlier in this same source file. This chunk wires `FoldTensorCastUnPackOp` into the dialect-level pattern population.

## Dependencies

Internal helpers and APIs referenced from outside this line range:

- `getNewMixedTileSizes`, `tensor::hasFoldableTensorCastOperand`, and `tensor::getUpdatedOperandsAfterCastOpFolding` feed the `UnPackOp` rewrite path immediately before this chunk.
- `UnPackOp::create`, `tensor::CastOp::create`, `PatternRewriter`, and discardable attribute APIs are MLIR operation construction/rewrite dependencies.
- `bindDims`, `AffineMap::get`, `AffineMapAttr`, `ArrayAttr`, `AffineDimExpr`, and affine-expression predicates implement map construction and validation.
- `getAffineResultPositions` is an earlier local helper that rejects non-affine-map attributes or non-dim affine results when checking default maps.
- `parseNamedStructuredOp` and `printNamedStructuredOp` are earlier local helpers for named structured op assembly.
- `RegionBuilderHelper`, `TypeFn`, and `BinaryFn` provide scalar region body generation.
- `verifyExtendedBatchVariantMatmulSemantic`, `verifyInputMaps`, and `verifyOutputMap` are earlier template helpers shared with `BatchMatmulOp`.
- `memref::foldMemRefCast`, `hasPureTensorSemantics`, `getGenericEffectsImpl`, and `getGenericSpeculatabilityImpl` provide generic fold/effect/speculation behavior.
- `generateLibraryCallName` provides linalg library symbol naming.
- `EraseDeadLinalgOp`, `FoldTensorCastConsumerOp`, `FoldTensorCastPackOp`, `FoldTensorCastUnPackOp`, and `InferStaticShapeOfOperands` are rewrite patterns registered by the dialect.
- `arith::ConstantOp::materialize` is the dialect's constant materialization backend.

## Risks And Edge Cases

- `FoldTensorCastUnPackOp` preserves discardable attributes even though the comment says strict semantics would discard them. This is intentional but fragile because downstream behavior may depend on attributes classified as discardable.
- The replacement `UnPackOp` may produce a more static result type than the original op. The inserted `tensor.cast` protects SSA type compatibility, but it also leaves cleanup to later canonicalization.
- `isDefaultIndexingMaps` only accepts affine dim expressions in the expected positions. Semantically equivalent maps with symbols, composed expressions, or altered but equivalent expression forms are not considered default.
- `hasUserDefinedMaps` uses direct `AffineMap` vector comparison. Any syntactically different but semantically equivalent map set triggers extended verification and custom printing.
- `isValidLhsRhsBroadcastMap` asserts fewer than three result dimensions. The shared verifier enforces `<= 3` before calling it for broadcasts, so a three-result broadcast map would satisfy the earlier bound but violate this assertion if it were ever classified as broadcast. The exact safety depends on `isBroadcasted` behavior outside this chunk.
- Broadcast validation has a TODO: requiring K to appear in each broadcast input map may be stricter than mathematically necessary.
- The region builder checks both cast results only after using them to request multiplication. If cast construction fails by returning null, the helper must tolerate null inputs to avoid diagnostics or crashes.
- The TableGen op has a `cast` attribute, but this chunk's region builder always uses signed casts. If non-default cast modes are intended, behavior depends on code outside this chunk.
- `fold` only invokes memref cast folding; tensor constant/shape folding for this op is not implemented here.
- `getEffects` returns no effects for pure tensor semantics and delegates memref behavior. Incorrect `hasPureTensorSemantics` classification would affect memory-effect modeling.

## Unresolved Cross-Chunk References

- The start of `FoldTensorCastUnPackOp::matchAndRewrite`, including how `newMixedTileSizes` is computed, is in the immediately preceding chunk.
- The op declaration in `LinalgStructuredOps.td` defines the public operands, attributes, builders, custom assembly, folder, verifier, and contraction interface; this chunk implements the C++ side only.
- `buildBatchReduceMatmulOp` is defined near the top of the file and initializes default maps for builders before delegating to `buildStructuredOp`.
- The shared batch matmul semantic verifier is earlier in this file and determines the full legality of transpose and broadcast maps.
- `parseNamedStructuredOp`, `printNamedStructuredOp`, generic effects/speculation helpers, and canonicalization pattern class bodies are all defined outside this chunk.
- Any dialect registration code that exposes `LinalgDialect::getCanonicalizationPatterns` and `materializeConstant` to MLIR infrastructure is outside this line range.

