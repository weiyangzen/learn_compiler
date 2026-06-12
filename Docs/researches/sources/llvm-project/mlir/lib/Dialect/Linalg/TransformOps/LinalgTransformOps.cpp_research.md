# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/TransformOps/LinalgTransformOps.cpp

## Purpose

This file implements the bulk of Linalg transform dialect operations. It connects transform handles and parameters to concrete Linalg, tensor, SCF, vector, bufferization, and GPU rewrite utilities, then reports newly created or transformed payload operations back to the transform dialect.

## Important APIs/data structures

- Transform op implementations use `TransformRewriter`, `TransformResults`, and `TransformState` to mutate payload IR and maintain handle mappings.
- Helpers such as `unpackSingleIndexResultPayloadOperations` and `reifyMixedParamAndHandleResults` convert transform params or handles into `OpFoldResult` and static integer vectors.
- Pattern-populating ops expose Linalg rewrite pattern sets such as fold-unit-extent, decompose-pad, pack/unpack folding, data-layout propagation, and extract-slice sinking.
- Major transform ops include bufferization/allocation, promotion, decomposition, fusion, tiling, packing, padding, vectorization, reduction splitting, loop conversion, convolution/matmul rewrites, Winograd conversion/decomposition, and copy-to-thread mapping.
- Interfaces used heavily include `LinalgOp`, `TilingInterface`, `PartialReductionOpInterface`, `DestinationStyleOpInterface`, `LoopLikeOpInterface`, and transform handle/param type interfaces.

## Control Flow

Most operations follow the same pattern: resolve payload handles from `TransformState`, validate payload types and attributes, set the rewriter insertion point, call a Linalg/SCF/vector helper, replace or erase old payload IR, and set transform results. Failure is reported as `DiagnosedSilenceableFailure`, with definite failures used for internal inconsistencies or verifier-level contract violations.

The tiling and fusion paths are the densest sections. `FuseOp` unpacks mixed tile sizes and interchange, configures `scf::SCFTilingOptions`, optionally installs cleanup patterns, applies tile-and-fuse to each target, replaces fused producers/consumers, and returns tiled ops plus loop handles. `FuseIntoContainingOp` repeatedly finds producer uses inside one containing op and tries direct extract-slice fusion, block-argument fusion through `scf.forall`, and fallback cloning.

Packing and padding operations build option objects from transform attributes and dynamic handles, then call Linalg helpers such as `pack`, `packMatmulGreedily`, `packTranspose`, `rewriteAsPaddedOp`, and pad hoisting utilities. Tiling operations support both `scf.for` and `scf.forall`, with `TileUsingForallOp` normalizing loop bounds when needed. Vectorization operations either greedily apply vectorization patterns under isolated regions or directly call `linalg::vectorize`.

## Dependencies

The file depends on many MLIR dialects and utilities: Affine, Arith, Bufferization, GPU, Linalg IR/transforms/utils, SCF tiling, Tensor, Transform, UB matchers, Vector transforms, Tiling and parallel-combining interfaces, pattern rewriting, and LLVM support helpers. It also includes generated transform-op enum and class definitions.

## Integration Points

This is the implementation backend for generated Linalg transform ops registered by `DialectExtension.cpp`. It is linked into `MLIRLinalgTransformOps`. It also consumes `GPUHeuristics.cpp` through `CopyMappingInfo` for `MapCopyToThreadsOp` and consumes custom syntax helpers from `Syntax.cpp` for parsing/printing certain op types.

## Risks

Handle cardinality is a recurring risk: many ops require exactly one payload op or one dynamic-size producer per target. Dynamic parameters must often be statically reified or point to single-result index operations. Several operations replace payload ops and must update transform state correctly; `FuseIntoContainingOp` explicitly uses `notifyPayloadOperationReplaced` for a containing-op replacement. Some paths intentionally treat unexpected helper failure as definite failure after preconditions have been checked. Vector transfer hoisting is documented as generally incorrect for distributed loops with memref semantics.

## Test/build signals

Build coverage comes from compiling generated transform op classes with this implementation and linking `MLIRLinalgTransformOps`. Behavioral tests should include transform interpreter tests for each operation family: tiling/fusion result handles, dynamic tile parameters, padding value parsing, pack transpose validation, vectorization failure paths, split and reduction tiling result ordering, and GPU copy-to-thread mapping.
