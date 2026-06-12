# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Vectorization.cpp

## Purpose

This file implements MLIR Linalg vectorization rewrites. It provides the public `mlir::linalg::vectorize` entry point, precondition checks, specialized lowerings for Linalg, tensor pad, pack, unpack, insert-slice, memref copy, and convolution cases, plus rewrite-pattern population for pad/vector forwarding and convolution vectorization.

The central goal is to turn structured Linalg/tensor operations into `vector` dialect operations such as `vector.transfer_read`, `vector.transfer_write`, `vector.contraction`, `vector.multi_reduction`, `vector.gather`, `vector.mask`, `vector.transpose`, and vector shape casts. The implementation supports both inferred static vector sizes and user-provided masked vector sizes, with restricted support for scalable vector dimensions and selected dynamic-shape cases.

## Important APIs/data structures

`VectorizationState` owns per-operation vectorization state. It computes the canonical vector shape, tracks scalable dimension flags, precomputes iteration-space sizes as SSA values, caches masks by affine masking map, and exposes `getCanonicalVecType` and `maskOperation`.

`VectorizationHookResult`, `VectorizationHookStatus`, `CustomVectorizationHook`, and `CustomVectorizationPrecondition` form the internal hook protocol used by generic Linalg body vectorization. Hooks cover `linalg.yield`, `linalg.index`, and `tensor.extract`, while ordinary elementwise operations are cloned in vector form.

`mlir::linalg::vectorizeOpPrecondition` and `mlir::linalg::hasVectorizationImpl` define the supported operation surface. Supported top-level operations are `linalg::LinalgOp`, `tensor::PadOp`, `linalg::PackOp`, `linalg::UnPackOp`, and `tensor::InsertSliceOp`.

`mlir::linalg::vectorize` is the main API. It dispatches to convolution vectorization, named contraction vectorization, generic Linalg vectorization, tensor pad vectorization, pack/unpack vectorization, or insert-slice vectorization, then returns `VectorizationResult`.

`mlir::linalg::vectorizeCopy` is a separate helper that vectorizes static-shape `memref.copy` into a full transfer read and transfer write.

`Conv1DGenerator` is the specialized convolution and pooling generator. It matches 1D convolution/pooling layouts, extracts vector slices, emits contractions, outer products, FMA or integer multiply/add loops, and writes the result back.

Pattern classes include `PadOpVectorizationWithTransferReadPattern`, `PadOpVectorizationWithTransferWritePattern`, `PadOpVectorizationWithInsertSlicePattern`, `LinalgCopyVTRForwardingPattern`, `LinalgCopyVTWForwardingPattern`, and `VectorizeConvolution`.

## Control Flow

The main vectorization flow starts in `mlir::linalg::vectorize`. It first calls `vectorizeOpPrecondition`, initializes `VectorizationState` for Linalg operations, then uses a `TypeSwitch` on the operation kind. Linalg convolution-like ops are handled by `vectorizeConvolution`; named contractions can go through `vectorizeAsLinalgContraction`; remaining Linalg ops are preprocessed by expanding `affine.apply` operations and then passed to `vectorizeAsLinalgGeneric`.

Generic Linalg vectorization builds an `IRMapping`, maps values defined above the Linalg region to themselves, converts block arguments to vector transfer reads or scalar passthroughs, then walks region operations in block order. For each operation, `vectorizeOneOp` tries custom hooks, clones constants, recognizes reductions, or clones elementwise ops with vector operand/result types. `linalg.yield` is special: it writes vectorized yielded values back to DPS init operands and appends the new top-level results.

Masking is coordinated through `VectorizationState::maskOperation`. The state derives a mask type from the canonical vector shape and an optional indexing map, skips masks when static iteration sizes exactly match vector shapes, optionally trusts dynamic dimensions under `assumeDynamicDimsMatchVecSizes`, and otherwise creates `vector.create_mask` plus `vector.mask`. Transfer reads and writes are marked in-bounds after masking when that is semantically justified.

Special top-level operations have direct rewrite flows. `vectorizeAsTensorPackOp` emits read or masked read, shape cast, transpose, and write. `vectorizeAsTensorUnpackOp` emits read, transpose, shape cast, and write. `vectorizeAsTensorPadOp` reads from the source with pad value and writes to an empty destination tensor. `vectorizeAsInsertSliceOp` derives a vector shape, reads the inserted source with a static pad value, and writes to the destination at slice offsets.

Convolution vectorization builds a `Conv1DGenerator`, tries non-channeled, NWC, NCW, NWC pooling, NCW pooling, and finally depthwise NWC forms. The generator reads whole input/filter/output vectors, optionally transposes NCW layouts into the common NWC form, unrolls over kernel width, extracts slices, emits vector contraction, outer product, pooling combiner, or depthwise multiply-accumulate, inserts result slices, transposes back when needed, and writes the full result.

## Dependencies

The file depends heavily on MLIR dialect APIs for Affine, Arith, Func, Linalg, Tensor, MemRef, and Vector. It also uses Linalg interfaces and transform utilities, vector maskable interfaces, vector utilities, structured op utilities, indexing utilities, slice analysis, region utilities, and LLVM ADT helpers.

Key external helper families referenced from included headers include Linalg shape/indexing helpers, convolution matchers, packing metadata helpers, vector masked read/write builders, affine expansion utilities, and reduction matching helpers. The file assumes the semantics of DPS operands, projected permutation indexing maps, iterator types, and vector transfer permutation maps from the surrounding MLIR infrastructure.

## Integration Points

The public functions in this file are integration points for Linalg transform passes and transform dialect operations that need programmatic vectorization. Pattern population functions register reusable rewrite patterns: `populatePadOpVectorizationPatterns` handles pad-user folding, and `populateConvolutionVectorizationPatterns` registers direct convolution vectorization.

The generated IR is intended for subsequent vector canonicalization, vector lowering, tensor/memref lowering, and affine/arith canonicalization. Several rewrites deliberately produce shape casts, broadcasts, masks, and transfer ops that downstream canonicalization is expected to simplify.

The file also integrates with convolution/pooling named-op recognition via `isaConvolutionOpInterface`, `matchConvolutionOpOfType`, and named Linalg op classes. Generic convolution matching depends on the body structure and reduction combiner shape, not only on op names.

## Risks

Dynamic shapes are supported only under narrow conditions. Generic dynamic vectorization relies on masks and valid user-provided vector sizes, while dynamic convolution support is limited to 1D depthwise NWC channel dimensions. Misusing `assumeDynamicDimsMatchVecSizes` can mark transfers in-bounds when runtime sizes do not actually match vector sizes.

Masking support assumes projected permutation-like maps after dropping zero results. Broadcast dimensions, 0-D vectors, and some masked transfer cases are explicitly limited or special-cased.

Convolution vectorization is layout- and rank-sensitive. It supports 1D convolution/pooling forms and selected depthwise forms, rejects 2D/3D convolution in this file, and has extra limitations around flattening with dynamic/scalable dimensions.

The code contains manual cleanup on failed depthwise FMA generation and comments warning about places where using `RewriterBase` as an `OpBuilder` can miss rewrite notifications. These are fragile areas for future edits.

Reduction handling assumes a single combiner operation for relevant output operands. Multiple reductions or non-commuting reduction-plus-consumer patterns are called out as unsupported or risky.

## Test/build signals

Build coverage comes from compiling this translation unit into the MLIR Linalg transforms library. Important compile-time signals are availability and signature compatibility for Linalg, Tensor, Vector, Affine, and MemRef APIs used here.

Behavioral test signals should include MLIR rewrite tests for static elementwise Linalg vectorization, reductions, named contractions, tensor.extract gather/contiguous/scalar-broadcast cases, pad/pack/unpack/insert-slice vectorization, masked dynamic-shape vectorization, scalable-vector preconditions, and the supported 1D convolution/pooling layouts.

Regression tests should also cover negative preconditions: unsupported dynamic dimensions, invalid vector sizes, unsupported scalable dimension placements, non-projected indexing maps, non-constant pad values, zero-sized tensor dimensions, unsupported convolution ranks/layouts, and masked copy-forwarding cases.
