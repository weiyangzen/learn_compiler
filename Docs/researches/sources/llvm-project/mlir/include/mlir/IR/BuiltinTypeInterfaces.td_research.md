# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinTypeInterfaces.td

## Purpose
`BuiltinTypeInterfaces.td` defines type interfaces that builtin and dialect types use to participate in vectors, dense attributes, floating-point behavior, memrefs, pointer-like semantics, and shaped-type utilities.

## Important APIs/Data Structures
`VectorElementTypeInterface` is a marker for types allowed as vector elements. `DenseElementTypeInterface` requires `getDenseElementBitSize`, `convertToAttribute`, and `convertFromAttribute` so types can be stored in `DenseElementsAttr`. `FloatTypeInterface` extends dense element and vector element contracts, requires `getFloatSemantics`, optionally supports `scaleElementBitwidth`, and adds `getWidth` and `getFPMantissaWidth`.

`MemRefElementTypeInterface` marks valid memref element types. `PtrLikeTypeInterface` requires memory space, optional element type, metadata presence, and `clonePtrWith`. `ShapedTypeInterface` requires `cloneWith`, `getElementType`, `hasRank`, and `getShape`, and emits extensive shared helpers for dynamic/static shape checks, rank, element count, dynamic-dim indexing, and element bit width.

## Control Flow
TableGen emits interface classes and traits. Concrete types declare or inherit interface methods in type definition files. For shaped types, generic helper methods call the concrete `hasRank`, `getShape`, `getElementType`, and `cloneWith` methods. Float types use default dense-element conversions that call helper functions declared in `BuiltinTypeInterfaces.h`.

## Dependencies
The file includes `mlir/IR/OpBase.td`. Generated code depends on MLIR `Type`, `Attribute`, `LogicalResult`, LLVM `ArrayRef`, `SmallVectorImpl`, numeric limits, and helper functions in `BuiltinTypeInterfaces.h`.

## Integration Points
`BuiltinTypes.td` attaches these interfaces to integer, index, float, complex, vector, tensor, memref, and pointer-like types. `DenseElementsAttr` depends on `DenseElementTypeInterface` for custom element serialization. Vector and memref verifiers use the element marker interfaces. Dialect-defined types can opt into the same infrastructure.

## Risks
Marker interfaces encode semantic promises even when they have no methods; adding them to downstream types without matching data layout or storage behavior can break transformations. `ShapedType` helper methods assert on unranked or dynamic shapes in several paths. Dense element conversion requires byte-sized or explicitly handled bit widths; packed formats require care.

## Test/Build Signals
Build signals include successful TableGen generation of `BuiltinTypeInterfaces.h.inc`. Tests should compile concrete implementers, verify dense element conversion round trips, reject invalid vector and memref element types, exercise pointer-like cloning for opaque and non-opaque types, and cover shaped helper methods for ranked, unranked, static, dynamic, and overflow-prone shapes.
