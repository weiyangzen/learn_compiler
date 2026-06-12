# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/SparseTensorRuntime.h

## Purpose

`SparseTensorRuntime.h` declares the public C ABI for the MLIR sparse tensor runtime support library. It is the boundary used by compiler-generated MLIR code, and in a smaller subset by external C-style runtimes, to create, inspect, mutate, read, write, and destroy sparse tensor runtime objects.

## Important APIs and Data Structures

- `_mlir_ciface_newSparseTensor` is the central materialization entry point for empty tensors, reader-backed tensors, packed-buffer tensors, and in-place COO sorting.
- `_mlir_ciface_sparseValues*`, `_mlir_ciface_sparsePositions*`, `_mlir_ciface_sparseCoordinates*`, and `_mlir_ciface_sparseCoordinatesBuffer*` return typed memref views into tensor storage.
- `_mlir_ciface_lexInsert*`, `_mlir_ciface_expInsert*`, and `endLexInsert` support runtime insertion workflows.
- Reader APIs include `_mlir_ciface_createCheckedSparseTensorReader`, `_mlir_ciface_getSparseTensorReaderDimSizes`, `_mlir_ciface_getSparseTensorReaderReadToBuffers*`, `getSparseTensorReaderNSE`, and `delSparseTensorReader`.
- Writer APIs include `createSparseTensorWriter`, `_mlir_ciface_outSparseTensorWriterMetaData`, `_mlir_ciface_outSparseTensorWriterNext*`, and `delSparseTensorWriter`.
- C-only helpers include `sparseLvlSize`, `sparseDimSize`, `delSparseTensor`, and `getTensorFilename`.

## Control Flow

Generated code passes strided memref descriptors for dimension sizes, level sizes, level types, and mappings into `_mlir_ciface_newSparseTensor`, along with overhead/value type tags and an `Action`. The runtime dispatches from the type tags and action to the correct storage instantiation and import path.

After creation, generated code obtains direct typed views to overhead or value buffers, inserts elements, finalizes lexicographic insertion, or streams data through reader/writer objects. Reader APIs first validate file metadata against expected shape and value type, then read coordinates and values into client-provided buffers.

## Dependencies

The ABI uses sparse tensor `Enums.h` for `Action`, `OverheadType`, `PrimaryType`, and `LevelType`; `CRunnerUtils.h` for memref descriptor and export definitions; `Float16bits.h`; standard integer types; and `<complex>` for complex value instantiations produced by the macro families.

## Integration Points

This is the callable surface emitted by MLIR sparse tensor lowering. The opaque `void *` tensor, reader, and writer handles hide C++ storage classes from generated code while preserving a stable C-compatible ABI.

## Risks

The API is type-tag driven and opaque-pointer based, so mismatched `OverheadType`, `PrimaryType`, memref element types, or action-specific pointer meanings can lead to runtime failures. Many entry points are intended only for compiler-generated code synchronized with MLIR's memref ABI. Buffer views expose direct storage, so lifetime and finalization order matter.

## Test and Build Signals

Build signals include C ABI symbol export coverage for every macro-generated overhead/value combination. Runtime signals include sparse tensor integration tests that create tensors through all actions, read/write extended FROSTT files, validate shape/type mismatches, insert and finalize elements, and confirm `sparseLvlSize`/`sparseDimSize` match the encoding metadata.
