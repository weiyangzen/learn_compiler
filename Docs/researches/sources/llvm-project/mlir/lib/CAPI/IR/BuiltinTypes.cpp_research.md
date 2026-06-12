# Research: sources/llvm-project/mlir/lib/CAPI/IR/BuiltinTypes.cpp

## Purpose
This file implements C API access to MLIR builtin types. It exposes predicates, constructors, checked constructors, names, type IDs, and structural accessors for integer, index, floating-point, none, complex, shaped, vector, tensor, memref, tuple, function, and opaque types.

## Important APIs/data structures
The main handle is `MlirType`, backed by MLIR C++ type classes such as `IntegerType`, `IndexType`, many builtin `Float*Type` classes, `NoneType`, `ComplexType`, `ShapedType`, `VectorType`, `RankedTensorType`, `UnrankedTensorType`, `MemRefType`, `UnrankedMemRefType`, `TupleType`, `FunctionType`, and `OpaqueType`. The file also uses `MlirContext`, `MlirLocation`, `MlirAttribute`, `MlirAffineMap`, `MlirStringRef`, and `MlirTypeID`.

## Control Flow
Most wrappers unwrap handles and call a single C++ method. Constructors build MLIR types from contexts, element types, shapes, layouts, encodings, memory spaces, and arrays converted with `ArrayRef` or `unwrapList`. Checked constructors pass `MlirLocation` into C++ `getChecked` APIs so diagnostics are emitted instead of relying only on assertions. Accessors extract sign semantics, widths, ranks, dimensions, scalable-vector flags, tensor encodings, memref layouts and strides, tuple elements, function inputs/results, and opaque type data.

## Dependencies
The file includes `mlir-c/BuiltinTypes.h`, `mlir-c/AffineMap.h`, `mlir-c/IR.h`, and support headers, along with C API wrappers for affine maps, IR, and support. C++ dependencies include `mlir/IR/AffineMap.h`, `mlir/IR/BuiltinTypes.h`, and `mlir/IR/Types.h`, plus standard `<algorithm>`.

## Integration Points
It is compiled into `MLIRCAPIIR` and underpins most C API operation, attribute, and rewrite APIs that need type handles. It integrates with `BuiltinAttributes.cpp` for shaped dense attributes, memref layout attributes, and typed string/float/integer attributes. It also feeds `IR.cpp` generic type parsing/printing and operation state construction.

## Risks
The file generally assumes callers pass handles of the expected type before using specialized accessors; many functions use `llvm::cast` and unchecked array positions. Shape and scalable-dimension arrays must have at least `rank` elements. `mlirMemRefTypeGetStridesAndOffset` assumes the caller provides output storage for all strides and a valid `offset` pointer. Memory space and layout nullability must match what the C++ constructors expect.

## Test/build signals
Build coverage is the `MLIRCAPIIR` target. Strong tests should construct every exposed builtin type, compare type IDs and names, verify checked constructor failures are diagnostic-producing, round-trip memref layouts and strides, and exercise dynamic/static shape helpers and vector scalable-dimension access.
