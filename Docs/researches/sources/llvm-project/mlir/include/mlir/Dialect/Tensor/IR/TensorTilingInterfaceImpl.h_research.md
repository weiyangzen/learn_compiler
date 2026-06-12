# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/TensorTilingInterfaceImpl.h

## Purpose
This header declares external Tiling interface models for selected Tensor dialect ops. It exists to attach tiling behavior without creating a cyclic library dependency between Tensor and Affine dialect code.

## Important APIs and Data Structures
The key API is `FailureOr<TilingResult> bubbleUpPadSlice(OpBuilder &, tensor::PadOp, ArrayRef<OpFoldResult> offsets, ArrayRef<OpFoldResult> sizes, bool generateZeroSliceGuard)`. It rewrites a slice of a `tensor.pad` into a slice of the source followed by a smaller pad. Registration APIs are `registerTilingInterfaceExternalModels` for `tensor.pad`, `tensor.pack`, and `tensor.unpack`, and `registerTilingInterfaceExternalModelsForPackUnPackOps` for only pack/unpack.

## Control Flow
Consumers call a registration function on a `DialectRegistry` before dialect loading. When tiling asks a supported Tensor op for tiles, the external model supplies tiling behavior. `bubbleUpPadSlice` computes adjusted source slice and pad bounds, optionally guarding zero-sized source slices by generating a full tensor fallback.

## Dependencies
The header depends on `mlir/IR/Dialect.h`, `OpBuilder`, `FailureOr`, `OpFoldResult`, `TilingResult`, and `tensor::PadOp`. The comment states the implementation depends on `affine.apply`, which is why the model is external rather than registered in the core Tensor dialect library.

## Integration Points
Tiling, tile-and-fuse, and transform dialect flows use these models to tile `tensor.pad`, `tensor.pack`, and `tensor.unpack`. `bubbleUpPadSlice` is an integration helper for rewrites that move `tensor.extract_slice` above `tensor.pad`.

## Risks
The main risk is missing registration or missing link dependencies: Tensor ops will still parse, but tiling queries will fail or report unsupported operations. Incorrect zero-slice guarding can produce invalid extract slices or change semantics at dynamic boundaries.

## Test and Build Signals
Build signals include successful compilation of the external model library with Affine and Tensor dependencies. Test signals should cover tiling `pad`, `pack`, and `unpack`, dynamic padding bounds, zero-sized slice guards, and transform/tile-and-fuse pipelines that require these external models.
