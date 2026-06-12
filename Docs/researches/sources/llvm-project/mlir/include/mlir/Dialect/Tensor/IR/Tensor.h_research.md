# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/IR/Tensor.h

## Purpose
This is the primary C++ header for the Tensor dialect. It includes generated Tensor dialect and operation classes and declares helper APIs for tensor ranges, cast folding, shape queries, canonical rank-reducing slice/insert operations, destination-style result creation, type comparison ignoring encoding, and rewrite pattern population.

## Important APIs and Data Structures
The file declares `getOrCreateRanges` for `OffsetSizeAndStrideOpInterface`, then includes generated `TensorOpsDialect.h.inc` and `TensorOps.h.inc`.

In `mlir::tensor`, helper APIs include `preservesStaticInformation`, `canFoldIntoConsumerOp`, `canFoldIntoProducerOp`, `hasFoldableTensorCastOperand`, `getUpdatedOperandsAfterCastOpFolding`, `foldTensorCast`, `getMixedSize`, `getMixedSizes`, `createCanonicalRankReducingExtractSliceOp`, `createCanonicalRankReducingInsertSliceOp`, `getOrCreateDestination`, `getOrCreateDestinations`, and `isSameTypeWithoutEncoding`.

It also defines `ControlConstantExtractSliceFusionFn` and declares pattern population functions `populateFoldConstantExtractSlicePatterns` and `populateFoldCollapseExtractPatterns`.

## Control Flow
The header itself is declaration-oriented. The declared helpers support common canonicalization and lowering flows: convert mixed static/dynamic offsets to ranges, fold tensor casts into producers or consumers when static information is preserved, query tensor dimensions as mixed values, synthesize rank-reducing slices/inserts at canonical zero offsets, create destination tensors for destination-style ops, and register rewrite patterns.

## Dependencies
The header depends on MLIR bytecode op interface, reshape utilities, builtin types, dialect/op implementation infrastructure, and many interfaces: cast, control flow, destination style, integer range inference, type inference, parallel combining, shaped ops, side effects, tiling, and view-like interfaces. It depends on generated Tensor TableGen output.

## Integration Points
Tensor dialect operations are foundational for sparse tensor slices, destination-style rewrites, bufferization, linalg integration, and canonicalization. `isSameTypeWithoutEncoding` is relevant to dialects such as SparseTensor that attach encodings to ranked tensor types. Destination helpers are shared by ops that implement `DestinationStyleOpInterface`.

## Risks
Cast folding helpers are intentionally conditional; using them without verifying producer/consumer support can produce invalid IR. Constant extract-slice folding is disabled by default because it can create large constants and hurt compile time/storage. Generated include dependencies must be present before compiling this header.

## Test and Build Signals
Signals include successful generation of Tensor dialect/operation headers and compilation of dialect users. Tests should cover tensor.cast canonicalization, mixed size queries, rank-reducing slice/insert creation, destination synthesis, encoding-insensitive type comparison, constant extract-slice folding control, and collapse/extract folding patterns.
