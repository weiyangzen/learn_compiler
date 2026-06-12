# Research: sources/llvm-project/mlir/include/mlir/Analysis/FlatLinearValueConstraints.h

## Purpose
`FlatLinearValueConstraints.h` bridges MLIR affine expressions, SSA values, and Presburger integer-relation machinery. It provides affine-friendly constraint-system APIs and a value-aware subclass that associates non-local variables with MLIR `Value`s.

## Important APIs/Data Structures
`FlatLinearConstraints` extends `presburger::IntegerPolyhedron`. It adds affine-map and integer-set conversion APIs, affine bound insertion, slice-bound extraction, map composition, local-variable flattening, and pretty dumping. It also exposes convenience methods for inserting/appending dimension, symbol, and local variables.

`FlatLinearValueConstraints` extends `FlatLinearConstraints` by storing SSA `Value`s as `presburger::Identifier`s in the underlying `PresburgerSpace`. It adds constructors from values and `IntegerSet`, `getValue`, `hasValue`, `getMaybeValues`, value-aware variable insertion, value lookup, projection by value, variable alignment, symbol merging, map alignment, and value-aware bounding-box union.

Free functions include `getFlattenedAffineExpr`, `getFlattenedAffineExprs` for maps and sets, `getMultiAffineFunctionFromMap`, and `alignAffineMapWithValues`.

## Control Flow
Affine expressions are flattened into coefficient vectors over dimensions, symbols, and locals. Division and modulo expressions may introduce local variables plus constraints tying them to original expressions. Bound APIs then add equalities or inequalities depending on `BoundType` and open/closed bound conventions. Value-aware operations keep the variable space aligned by inserting, moving, or merging identifiers alongside matrix columns.

## Dependencies
The header depends on Presburger `IntegerRelation` and `Matrix`, MLIR affine expression/map/set types, operation definitions, `Value`, `MemRefType`, and optional values. It forwards `MultiAffineFunction` for conversion from affine maps.

## Integration Points
Affine analyses and transformations use these classes to represent loop bounds, memref index domains, dependence constraints, and symbolic extents. The value-aware form integrates directly with MLIR SSA by preserving which variable represents which `Value`. Presburger functions consume the resulting integer polyhedra for emptiness, projection, simplification, and set operations.

## Risks
Affine-map dimensions and symbols must match the constraint-system space, and many mismatches are assertion failures. Semi-affine support is limited: conservative modulo bounds can be enabled, but semi-affine floor division, ceiling division, and multiplication can still fail. Local-variable explicit representation may be unavailable, preventing conversion back to `IntegerSet`. Value identifiers are only valid for non-local variables, and missing values affect alignment and equality decisions.

## Test/Build Signals
Tests should cover flattening of affine maps with div/mod, conservative semi-affine modulo bounds, open and closed lower/upper bounds, integer-set round trips, slice-bound extraction, value lookup/projection, variable alignment across two systems, and failure paths for unsupported semi-affine expressions. Build signals include API changes in affine map/set types or Presburger identifier storage.
