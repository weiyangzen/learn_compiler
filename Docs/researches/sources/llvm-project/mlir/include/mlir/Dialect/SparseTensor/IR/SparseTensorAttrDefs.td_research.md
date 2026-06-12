# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/SparseTensorAttrDefs.td

## Purpose
Defines SparseTensor dialect attributes, typed attribute constraints, sparse tensor encoding schema, storage specifier enums, type predicates, sort-kind enum, and coordinate transform direction enum.

## Important APIs/data structures
- `I64BitSetAttr` and `I64BitSetArrayAttr` represent sets of sparse levels.
- `DimensionAttr` and `LevelAttr` distinguish semantic tensor dimensions from storage levels.
- `SparseTensorDimSliceAttr` models per-dimension slicing with offset, size, stride, and dynamic sentinels.
- `SparseTensorEncodingAttr` encodes level types, dimension-to-level and level-to-dimension affine maps, overhead bitwidths, explicit/implicit values, and dimension slices.
- `SparseTensorStorageSpecifierKindEnum` classifies storage specifier fields such as position memory size, coordinate memory size, and value memory size.
- Predicates and constraints define sparse tensor, sparse tensor slice, and indexing-scalar-like types.
- `SparseTensorSortKindEnum` and `SparseTensorCrdTransDirectionEnum` model algorithm choices and coordinate transform directions.

## Control flow
TableGen emits C++ attribute classes, enum classes, verifiers, and parser/printer hooks. At runtime, sparse encodings guide sparsification and storage-layout lowering by describing how semantic dimensions map onto physical sparse levels.

## Dependencies
Depends on MLIR attribute/type bases, enum attributes, op assembly interfaces, tensor encoding interfaces, and `SparseTensorBase.td`.

## Integration points
Generated classes are included by `SparseTensor.h`. Encoding attributes are attached to ranked tensor types and consumed by sparse compiler passes, verifiers, and runtime lowering.

## Risks
- Encoding map semantics are complex; invalid inverse maps or inconsistent level ranks can produce incorrect generated loops/storage.
- Dynamic slice sentinels use `-1`, so verifiers must distinguish valid static values from dynamic markers.
- Explicit/implicit value support is semantically specialized and currently restricted; transformations must preserve value semantics.
- Typographical or enum-name changes affect IR syntax and serialized attributes.

## Test/build signals
Tests should cover encoding parser/printer examples, verifier failures for illegal level properties/bitwidths/maps/slices, storage specifier enum round-trips, sparse tensor type predicates, and sort/coordinate-direction attributes.
