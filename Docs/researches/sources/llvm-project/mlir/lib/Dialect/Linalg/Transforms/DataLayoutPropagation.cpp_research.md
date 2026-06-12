# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/DataLayoutPropagation.cpp

## Purpose

`DataLayoutPropagation.cpp` implements rewrite patterns that move layout-changing tensor operations across Linalg and tensor operations. The main focus is propagating `linalg.pack` upward through producers and `linalg.unpack` downward through consumers, so computation can happen directly in packed layouts. It also sinks `tensor.extract_slice` through `linalg.generic` by padding operands and slicing the result.

This file provides pattern population functions, not a standalone pass body in the visible code, although it includes the generated pass definition for data layout propagation.

## Important APIs/data structures

- `PackInfo` maps pack/unpack tiling information from an operand's indexing map onto the `linalg.generic` iteration domain. It records tiled loop positions, tile sizes, inner point-loop positions, and outer-dimension permutation on the domain.
- `getPackingInfoFromOperand()` derives `PackInfo` from a `PackOp` or `UnPackOp` attached to a generic operand.
- `PackedOperandDetails` records per-operand packed tile sizes, inner dims, outer permutation, and rewritten indexing map.
- `getPackedOperandDetails()` computes whether an operand needs packing and whether padding is required.
- `getOrCreatePackedViewOfOperand()` returns either the original operand and updated indexing map or creates a `linalg.pack` into a destination tensor with poison padding.
- `packGenericOp()` rebuilds a `linalg.generic` over a packed iteration domain and clones the original region.
- Pattern classes include `BubbleUpPackOpThroughGenericOpPattern`, `BubbleUpPackThroughPadOp`, `BubbleUpPackOpThroughReshapeOp`, `PushDownUnPackOpThroughGenericOp`, `PushDownUnPackThroughPadOp`, `PushDownUnPackOpThroughReshapeOp`, and `PushDownExtractSliceOpThroughGenericOp`.
- `SliceDimInfo` records offset, slice size, and original output size for partial slice sinking.

## Control Flow

Pack bubbling through generic starts from a `linalg.pack` whose source is a single-result `linalg.generic`. The pattern checks the user control function, rejects gather-like bodies using `tensor.extract` or `linalg.index`, rejects multi-result or multi-use recomputation cases, disallows explicit pack padding, derives packing information from the init operand, handles pack destination dominance, creates packed input/output operands, rebuilds the generic with additional inner parallel loops, and replaces the pack with the packed generic result.

Pack bubbling through `tensor.pad` moves `pack(pad(x))` to `pad(pack(x))` when padding is constant, the pack has no padding value, the pack destination is `tensor.empty`, and padded dimensions do not overlap tiled dimensions. It adjusts low/high pads for outer permutations and appends zero padding for inner point loops.

Pack bubbling through reshape handles `tensor.collapse_shape` and `tensor.expand_shape`. These paths require pure tensor semantics, one-use source, static tile sizes, and controlled propagation. They project packed dimensions through reassociation maps, validate divisibility by tile sizes, update outer permutations, and rebuild the reshape around a new pack.

Unpack pushing through generic is the dual of pack bubbling. It finds exactly one unpack-producing operand, derives pack info, rebuilds the generic on packed operands, folds compatible unpack-pack pairs, and adds an unpack after the packed generic only if the output was affected. Unpack pushing through pad and expand-shape similarly adjusts padding or reassociation before recreating the unpack.

Extract-slice sinking finds a controlled `tensor.extract_slice` input to a single-result generic, rejects rank-reducing and strided slices, computes partial slice dimensions, pads other operands and possibly the output with poison for full-domain computation, clones the generic over padded operands, then extracts the requested result slice.

## Dependencies

- Linalg ops and utilities: `GenericOp`, `PackOp`, `UnPackOp`, indexing maps, iterator types, `getPrunedAttributeList`.
- Tensor ops: `PadOp`, `EmptyOp`, `CollapseShapeOp`, `ExpandShapeOp`, `ExtractSliceOp`.
- Affine ops/utilities for composed affine apply and index arithmetic.
- UB dialect `ub::PoisonOp` for padding values when semantic padding is permitted by the caller.
- Dominance analysis for moving pack destinations safely.
- Indexing and reshape utilities such as permutation inversion/application and reassociation inference.
- Caller-provided `ControlPropagationFn` and `PoisonPaddingOk` policy.

## Integration Points

- `populateDataLayoutPropagationPatterns()` registers pack/unpack propagation patterns for generic, pad, and reshape operations.
- `populateExtractSliceSinkingPatterns()` registers extract-slice sinking through `linalg.generic`.
- The control function is the main integration policy hook; callers decide which operands may participate.
- The generated packed generics keep original generic attributes via `getPrunedAttributeList`, making them compatible with downstream Linalg canonicalization, tiling, vectorization, and bufferization.
- Pack/unpack folding opportunities are created intentionally when equivalent tiles and permutations make `unpack` followed by `pack` redundant.

## Risks

- The transformations are guarded by many structural restrictions. Unsupported cases include gather semantics, multiple generic results, multiple unpack operands, some multi-use producer cases, non-constant pad values, explicit pack padding, rank-reducing slices, strided slices, and dynamic tile sizes for reshape propagation.
- `PoisonPaddingOk` is semantically important. Propagating through operations that observe padding values can introduce undefined or NaN-like behavior if poison reaches meaningful computation.
- Dominance of pack destinations must be preserved when moving packs above producers; mishandling non-empty destinations could break SSA validity.
- Outer-dimension permutations with non-affine indexing expressions are conservatively rejected because reordering compound expressions can change semantics.
- Extract-slice sinking pads operands and computes over larger domains, which can introduce extra work and relies on poison not being observed in invalid regions.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms` with Tensor, Linalg, Affine, UB, and analysis dependencies.
- Positive tests should cover pack bubbling through generic, pad, collapse shape, and expand shape; unpack pushing through generic, pad, and expand shape; and extract-slice sinking through generic.
- Negative tests should cover gather semantics, multi-result generics, disallowed control-function operands, dynamic tiles in reshape propagation, non-constant pad values, tiled padded dimensions, rank-reducing slices, and non-unit slice strides.
- IR checks should verify added inner parallel iterator loops, rewritten indexing maps, preserved attributes, adjusted outer permutations, and expected pack/unpack folding.
