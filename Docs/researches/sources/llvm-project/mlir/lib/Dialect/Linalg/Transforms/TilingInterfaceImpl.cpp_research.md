# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/TilingInterfaceImpl.cpp

## Purpose

`TilingInterfaceImpl.cpp` attaches MLIR tiling-related external interfaces to Linalg operations. It lets generic and named Linalg ops, plus `linalg.pack` and `linalg.unpack`, participate in the common `TilingInterface` and partial-reduction tiling infrastructure without moving all of that logic into op definitions.

## Important APIs/data structures

- `LinalgOpTilingInterface<LinalgOpTy>` implements loop iterator queries, iteration domains, tiled op construction, result tile mapping, producer/consumer fusion queries, and scalar buffer lowering for Linalg ops.
- `LinalgOpPartialReductionInterface<LinalgOpTy>` implements partial-reduction initialization, tiled partial-reduction creation, merge reduction generation, and partial-result tile position queries.
- `PackOpTiling` and `UnPackOpTiling` implement `TilingInterface` for `linalg.pack` and `linalg.unpack`, including tensor tiling, consumer/producer fusion support, and buffer scalar implementations.
- Key helper structures include `InitSliceInfo` for partial-reduction init slices and `UnpackTileDimInfo` for aligned versus unaligned unpack tiles.
- Important helper routines include `getIndicesForAccess`, `inlinePayload`, `getMappedOffsetAndSize`, `getPartialResultAffineMaps`, `getInitSliceInfo*`, `getPackUnPackIterationDomain`, `applyPermToRange`, `computeInterchangeFromDimPos`, and `interchange`.

## Control Flow

For regular Linalg ops, `getIterationDomain` derives loop ranges from operand shapes through the op's shapes-to-loops affine map. `getTiledImplementation` builds tiled operands with `makeTiledShapes`, clones the Linalg op over those operands, offsets `linalg.index` uses, and returns the cloned op plus generated slice ops. Tile-position methods map operand or result tiles back to iteration-space offsets and sizes by checking affine indexing maps and filling unmapped dimensions from the full iteration domain.

Partial-reduction tiling starts by expanding output indexing maps with selected reduction dimensions. It creates identity-filled tensors for partial results by matching the reduction combiner and asking arith utilities for the neutral element. Tiling then slices inputs and partial init tensors, updates init maps and iterator types depending on the outer-reduction or outer-parallel strategy, builds a generic or cloned op for the partial computation, and later emits `linalg.reduce` ops to merge partial tensors into original inits.

`PackOpTiling` tiles pack operations over the unpacked source domain. It translates outer tile offsets and sizes through `outer_dims_perm` and inner tile sizes, slices source and destination tensors, builds a smaller `PackOp`, and can emit scalar memref loads/stores with padding guards. `UnPackOpTiling` tiles over destination dimensions, computes which packed source rows are needed, handles perfect and partial inner-tile alignment, optionally creates an expanded temporary result followed by an extract slice, and supports scalar memref lowering through quotient/remainder index reconstruction.

Registration is centralized in `registerTilingInterfaceExternalModels` and `registerTilingInterfaceExternalModelsForPackUnPackOps`, which attach the external models to `GenericOp`, all generated structured Linalg ops, and pack/unpack operations.

## Dependencies

This file depends on MLIR affine utilities, arith builders and constants, Linalg IR and utilities, memref load/store/subview support, tensor slice/empty utilities, SCF loops, indexing/static-value utilities, builtin shaped type interfaces, `TilingInterface`, `PartialReductionOpInterface`, and `ValueBoundsOpInterface`. It also includes generated structured op declarations through `LinalgStructuredOps.cpp.inc` during registration.

## Integration Points

The external models are consumed by tiling, fusion, and transform-dialect flows that operate through `TilingInterface` rather than Linalg-specific pattern classes. The scalar implementations integrate with loop materialization for buffer semantics. Partial-reduction hooks integrate with reduction tiling strategies and `linalg.reduce`. Pack/unpack tiling integrates with tensor slice canonicalization, destination-passing style, and producer/consumer fusion legality checks.

## Risks

Tile mapping relies on indexing maps being projected permutations or simple affine dim expressions in several paths; unsupported maps either fail or emit op errors. Incorrect offset/size composition can create out-of-bounds slices, especially for padded pack/unpack or partial inner tiles. Pack consumer fusion intentionally rejects non-multiple tile relationships because one source tile can span multiple packed rows. Partial-reduction identity discovery depends on recognizing a single combiner op with a neutral arith element. Buffer scalar implementations must keep permutation, quotient/remainder, padding, and memref indexing logic consistent with tensor tiling semantics.

## Test/build signals

Build signals include successful compilation of Linalg transforms and generated structured-op registration. Useful test signals include MLIR tiling/fusion tests for named and generic Linalg ops, partial-reduction tiling tests with both outer strategies, pack/unpack tiling tests with `outer_dims_perm`, dynamic tile sizes, padding, perfect and partial tiles, and buffer-lowering tests that validate scalar load/store indexing. Negative tests should cover unsupported affine maps, non-tensor pack/unpack tiling paths, and fusion cases rejected by inner-tile alignment checks.
