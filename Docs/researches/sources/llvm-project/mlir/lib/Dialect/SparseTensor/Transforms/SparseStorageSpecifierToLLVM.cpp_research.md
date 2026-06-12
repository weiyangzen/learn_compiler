# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseStorageSpecifierToLLVM.cpp

## Purpose

This file lowers `sparse_tensor` storage specifier values to literal LLVM struct values. It supplies the `StorageSpecifierToLLVMTypeConverter` and conversion patterns for initializing, reading, and writing `StorageSpecifierType` metadata used by sparse tensor storage lowering.

## Important APIs/data structures

- `StorageSpecifierToLLVMTypeConverter` registers identity conversion for other types and `convertSpecifier` for `StorageSpecifierType`.
- `getSpecifierFields(StorageSpecifierType)` constructs the LLVM struct body: level sizes, memory sizes, and optional slice dim offsets/strides.
- `SpecifierStructBuilder` wraps a struct SSA value and emits `LLVM::ExtractValueOp` / `LLVM::InsertValueOp` accesses for fields.
- Field positions are fixed by `kLvlSizePosInSpecifier`, `kMemSizePosInSpecifier`, `kDimOffsetPosInSpecifier`, and `kDimStridePosInSpecifier`.
- `SpecifierGetterSetterOpConverter<Base, SourceOp>` centralizes conversion for `GetStorageSpecifierOp` and `SetStorageSpecifierOp`.
- `populateStorageSpecifierToLLVMPatterns` registers get, set, and init conversion patterns.

## Control Flow

The type converter maps each storage specifier to a literal LLVM struct whose array lengths come from the sparse tensor encoding. `StorageSpecifierInitOpConverter` replaces init ops with a poison struct populated through `SpecifierStructBuilder::getInitValue`; memory-size fields are zeroed for fresh values or copied from a source specifier.

Get/set conversion dispatches on `StorageSpecifierKind`. Level size, dim offset, and dim stride directly index fixed arrays. Position, coordinate, and value memory sizes consult `StorageLayout` to translate a field kind plus optional level into a memory-size field index. Setters return the updated struct SSA value; getters return the extracted index-typed value.

## Dependencies

- `Utils/CodegenUtils.h` for `genCast` and constants.
- `SparseTensorStorageLayout.h` for `StorageSpecifierType`, `StorageLayout`, field-kind mapping, and encoding metadata.
- LLVM dialect struct/array ops and `StructBuilder`.
- Sparse tensor transform pass declarations from `Passes.h`.

## Integration Points

This is part of the sparse tensor lowering path before or during LLVM conversion. Other conversion patterns can use `StorageSpecifierToLLVMTypeConverter` to keep sparse metadata values legal for LLVM dialect lowering. The generated struct layout is an ABI-like contract with code that later reads level sizes and buffer memory sizes.

## Risks

- The file hardcodes 64-bit integer fields because LLVM structs cannot contain MLIR `index` fields; this can drift from the configured index lowering type.
- The accessor dispatch assumes every `StorageSpecifierKind` is covered; unknown kinds reach `llvm_unreachable`.
- Slice fields only exist when `enc.isSlice()`, so callers must not request dim offset/stride on non-slice specifiers.
- The memory-size field indexing depends on `StorageLayout` staying consistent with `getNumDataFieldsFromEncoding`.

## Test/build signals

Relevant build signals are sparse tensor to LLVM conversion tests that check emitted LLVM structs, `llvm.extractvalue`, and `llvm.insertvalue` for storage specifier ops. Slice storage tests should cover dim offset and stride fields. Negative or verifier tests should catch illegal get/set kinds and mismatched specifier encodings before this conversion runs.
