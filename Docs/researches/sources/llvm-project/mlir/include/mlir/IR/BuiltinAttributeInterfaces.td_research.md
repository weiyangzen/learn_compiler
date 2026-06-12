# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinAttributeInterfaces.td

## Purpose
`BuiltinAttributeInterfaces.td` is the TableGen source for builtin attribute interfaces. It defines typed attributes, raw blob attributes, generic elements attributes, and memref layout attributes, then emits the C++ interface classes consumed by the builtin attribute headers.

## Important APIs/Data Structures
`TypedAttrInterface` requires `getType()`. `BlobAttrInterface` requires `getData()` returning contiguous raw bytes. `ElementsAttrInterface` extends `TypedAttrInterface` and defines `getValuesImpl(TypeID)`, `isSplat()`, and `getShapedType()`, plus generated accessors such as `getElementType`, `getNumElements`, `isValidIndex`, `getFlattenedIndex`, `getValues<T>`, `value_begin<T>`, and failable `tryGetValues<T>`.

The elements interface expects concrete attributes to provide tuple aliases `ContiguousIterableTypesT` and/or `NonContiguousIterableTypesT` and `try_value_begin_impl(OverloadToken<T>)` overloads. `MemRefLayoutAttrInterface` requires `getAffineMap()` and supplies defaults for `isIdentity`, `verifyLayout`, and `getStridesAndOffset`.

## Control Flow
Generated code for `ElementsAttrInterface` receives a requested element `TypeID`. It searches contiguous iterable types first, then non-contiguous types. When a match is found, it calls the concrete `try_value_begin_impl`. Contiguous results become an `ElementsAttrIndexer` from the first element pointer; non-contiguous results become an indexer from the iterator. If no type matches or the concrete hook fails, the interface returns failure.

For memref layouts, default methods forward to affine-map helpers declared in the C++ header, using the attribute's affine map and the provided memref shape.

## Dependencies
This TableGen file includes `mlir/IR/OpBase.td` and emits C++ that depends on `TypeID`, `FailureOr`, `ElementsAttrIndexer`, `ShapedType`, `AffineMap`, `SmallVectorImpl`, and MLIR diagnostic callbacks. It is paired with `BuiltinAttributeInterfaces.h`, which supplies the runtime iterator support.

## Integration Points
Concrete builtin attributes in `BuiltinAttributes.td` declare these interfaces to expose uniform APIs. Dialect authors can implement the same interfaces for custom attributes. Memref types consume `MemRefLayoutAttrInterface` through layout attributes such as `AffineMapAttr`.

## Risks
The generated elements API assumes concrete iterable tuple declarations and overloads are complete and type-consistent. A missing or incorrect `try_value_begin_impl` makes generic iteration fail or assert. Contiguous iteration takes the address of the first dereferenced iterator, so concrete contiguous iterators must refer to stable contiguous storage. Layout attributes must not return null affine maps.

## Test/Build Signals
TableGen generation of `BuiltinAttributeInterfaces.h.inc` is the primary build signal. Tests should verify typed and blob attributes expose their interface methods, elements attributes support all declared iterable types, failable iteration works for unsupported types, splat defaults are honored, multidimensional indexing flattens correctly, and memref layout verification rejects invalid affine layouts.
