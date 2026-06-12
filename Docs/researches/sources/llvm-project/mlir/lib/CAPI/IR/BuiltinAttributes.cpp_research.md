# Research: sources/llvm-project/mlir/lib/CAPI/IR/BuiltinAttributes.cpp

## Purpose
This file implements the C API wrappers for MLIR builtin attributes. It exposes constructors, type predicates, accessors, type IDs, and raw-data helpers for location-like attributes, primitive attributes, symbol/type/unit attributes, dense and sparse element attributes, dense resource attributes, and strided layout attributes.

## Important APIs/data structures
The exported API is centered on `MlirAttribute`, with related handles such as `MlirAffineMap`, `MlirIntegerSet`, `MlirType`, `MlirContext`, `MlirStringRef`, and `MlirTypeID`. It wraps MLIR C++ classes including `AffineMapAttr`, `ArrayAttr`, `DictionaryAttr`, `FloatAttr`, `IntegerAttr`, `BoolAttr`, `IntegerSetAttr`, `OpaqueAttr`, `StringAttr`, `SymbolRefAttr`, `FlatSymbolRefAttr`, `TypeAttr`, `UnitAttr`, `ElementsAttr`, `DenseArrayAttr`, `DenseElementsAttr`, `DenseResourceElementsAttr`, `SparseElementsAttr`, and `StridedLayoutAttr`.

## Control Flow
Most functions follow a thin `unwrap` inputs, call the C++ attribute method, and `wrap` the result pattern. Construction functions convert C arrays into `SmallVector` or `ArrayRef` before calling static `get` methods. Dense elements APIs branch by representation: attribute arrays, raw buffers, typed splats, typed element arrays, strings, reshape, indexed values, and splat values. Dense resource APIs build `AsmResourceBlob` or unmanaged resource blobs and optionally install a C deleter callback.

## Dependencies
The file depends on public C headers `mlir-c/BuiltinAttributes.h` and `mlir-c/Support.h`, C API wrappers for affine maps, integer sets, IR, and support, plus C++ headers for `AsmState`, `Attributes`, `BuiltinAttributes`, and `BuiltinTypes`. It relies heavily on LLVM utilities such as `llvm::isa`, `llvm::cast`, `ArrayRef`, and `APInt`.

## Integration Points
These wrappers are part of the `MLIRCAPIIR` library and are consumed by external C clients and language bindings that need to inspect or construct builtin MLIR attributes. The APIs integrate with `BuiltinTypes.cpp` through shaped types and memref layout attributes, with `IntegerSet.cpp` and affine map wrappers through attribute payloads, and with `IR.cpp` through generic attribute parsing/printing and operation attribute APIs.

## Risks
Many accessors use unchecked `llvm::cast` and direct indexing, so callers must use the matching `mlirAttributeIsA*` predicate and valid indices first. Raw dense buffer construction returns a null attribute on invalid buffers, but most other constructors assume valid type/value combinations. Dense resource attributes have lifetime risk around external buffers and deleter callbacks. Integer word extraction assumes the caller allocated enough output words from `mlirIntegerAttrGetValueNumWords`.

## Test/build signals
Build coverage comes from compiling this translation unit into `MLIRCAPIIR`. Useful behavioral checks include C API tests that round-trip each builtin attribute through construction, predicate, accessor, and printer paths; invalid dense raw-buffer tests; dense resource deleter tests; and symbol/string/dictionary lookup tests.
