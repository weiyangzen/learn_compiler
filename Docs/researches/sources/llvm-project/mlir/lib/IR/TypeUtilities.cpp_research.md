# Research: sources/llvm-project/mlir/lib/IR/TypeUtilities.cpp

## Purpose
`TypeUtilities.cpp` implements generic helpers for querying element types, flattening tuple types, matching opaque types, verifying shape compatibility, iterating shaped element types, and inserting/filtering type lists.

## Important APIs/data structures
- `getElementTypeOrSelf` overloads accept `Type`, `Value`, and `Attribute`.
- `getFlattenedTypes(TupleType)` returns a vector containing recursively flattened tuple element types.
- `isOpaqueTypeWithName` checks dialect namespace and type data for `OpaqueType`.
- `verifyCompatibleShape` overloads compare raw shape arrays and shaped/scalar types.
- `verifyCompatibleShapes` compares two `TypeRange`s or all types in one `TypeRange`.
- `verifyCompatibleDims` accepts dynamic dimensions or a common static dimension.
- `OperandElementTypeIterator` and `ResultElementTypeIterator` map shaped values to element types.
- `insertTypesInto` and `filterTypesOut` produce modified type ranges backed by caller-provided storage.

## Control Flow
Element-type helpers dyn-cast shaped or typed entities and return the underlying element type when available. Shape compatibility for arrays requires equal rank and each static dimension pair either equal or paired with a dynamic dimension. Type compatibility requires both scalar or both shaped, and unranked shaped types are accepted. Multi-type compatibility rejects mixtures of shaped and non-shaped types, rejects scalable and non-scalable vector mixtures, ignores unranked shapes for rank/dimension checks, then verifies common rank and compatible dimensions. Insert/filter helpers append selected type ranges into provided storage and return either the original range when unchanged or the storage-backed range.

## Dependencies
The file depends on type utility headers, attributes, builtin types, base types, values, LLVM small-vector extras, and numeric algorithms. It uses `ShapedType`, `VectorType`, `TensorType`-style shaped semantics through builtin types.

## Integration Points
Operation trait verifiers in `Operation.cpp` use these helpers for same-shape, same-element-type, and same-type checks. Dialect verifiers and builders use them to reason about tensor/vector/scalar compatibility without duplicating shape logic. Type-list modification helpers support operation/result rewriting utilities.

## Risks
Element-type helpers for attributes return null type when the attribute is not typed, so callers must handle empty results. Compatibility deliberately ignores element type in shape helpers, which is correct for shape checks but insufficient for full type equality. The all-types compatibility path has special scalable-vector behavior and may reject otherwise shape-compatible mixed vector/tensor sets. `insertTypesInto` assumes indices correspond to insertion positions in increasing order; the function asserts only size parity with new types.

## Test/build signals
Signals include verifier tests for static/dynamic shape compatibility, unranked shaped types, scalar-vs-shaped mixtures, scalable vector mixtures, tuple flattening, opaque type checks, and insert/filter type-list utilities. Operation trait tests that rely on same shape or element type are indirect coverage.
