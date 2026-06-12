# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorStorageLayout.h

## Purpose
This header documents and declares the sparse tensor low-level storage layout used after sparse tensor types are lowered to concrete fields. It explains the compound storage scheme: per-level position and coordinate memrefs where needed, a values memref, and a `sparse_tensor.storage_specifier` metadata struct containing level sizes and memref used sizes. It also captures special layout cases such as trailing COO regions stored as array-of-structures coordinates and sparse tensor slices that reuse underlying memrefs with extra offset/stride metadata.

## Important APIs and Data Structures
`SparseTensorFieldKind` classifies fields as storage specifier, position memref, coordinate memref, or values memref. The enum values for data fields intentionally align with `StorageSpecifierKind` so `toSpecifierKind` and `toFieldKind` can convert between field categories and specifier metadata kinds.

`FieldIndex` is an `unsigned` alias used to make APIs that return or consume storage field positions self-documenting.

`StorageLayout` is the central query object. It is built from either `SparseTensorType` or `SparseTensorEncodingAttr` and exposes `foreachField`, `getMemRefFieldIndex`, `getNumFields`, `getNumDataFields`, and `getFieldIndexAndStride`. The free helpers `getNumFieldsFromEncoding`, `getNumDataFieldsFromEncoding`, `foreachFieldInSparseTensor`, and `foreachFieldAndTypeInSparseTensor` provide convenient access without naming the class.

## Control Flow
The declared control flow is callback-driven. `StorageLayout::foreachField` walks the fields implied by an encoding in storage order, passing the field index, kind, level, and level type to a callback. Other layout queries are expected to rely on this enumeration rather than duplicating index arithmetic. `getFieldIndexAndStride` is the lower-level lookup used by `getMemRefFieldIndex` for a requested field kind and optional level.

## Dependencies
The file depends on `SparseTensor.h` for generated sparse tensor dialect declarations and on `SparseTensorType.h` for the normalized wrapper around ranked tensor types. It also relies on sparse tensor encoding concepts such as `SparseTensorEncodingAttr`, `StorageSpecifierKind`, `Level`, and `LevelType`.

## Integration Points
This layout is consumed by sparse tensor codegen, storage specifier lowering, and operations that expose storage arrays such as `sparse_tensor.positions`, `sparse_tensor.coordinates`, `sparse_tensor.coordinates_buffer`, and `sparse_tensor.values`. The layout comments also connect to `tensor.extract_slice`, since sparse slices reuse storage with additional metadata.

## Risks
The layout is sensitive to exact field ordering. Any ad hoc index calculation outside `StorageLayout::foreachField` risks becoming inconsistent with COO/AOS, batching, loose compressed levels, or slice metadata. The TODO about batched `memSizes` notes a current limitation: metadata assumes every batch uses the same memory size. Conversion between `SparseTensorFieldKind` and `StorageSpecifierKind` asserts on invalid categories, so callers must not request storage specifier metadata for the storage-spec field or level size as a data field.

## Test and Build Signals
This header has no direct build rule, but it is pulled through SparseTensor IR libraries. Useful validation signals include compiling sparse tensor codegen and storage-specifier lowering, and MLIR tests that check generated field signatures for CSR, COO, batched layouts, trailing COO coordinates buffers, and sparse slice storage metadata.
