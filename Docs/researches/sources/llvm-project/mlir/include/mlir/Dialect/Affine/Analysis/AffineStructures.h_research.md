# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/Analysis/AffineStructures.h

## Purpose
Declares affine-aware constraint and relation types layered on MLIR Presburger/linear-constraint infrastructure.

## Important APIs/data structures
`FlatAffineValueConstraints` extends `FlatLinearValueConstraints` with Affine dialect domain, bound, slice, composition, and value-aware helper methods. `FlatAffineRelation` represents domain-to-range relations with separate domain/range dimension counts, though it is marked deprecated in favor of `IntegerRelation` identifiers.

## Control flow
Callers add loop/parallel/if domains, add affine bounds, compose affine value maps, and derive relations from maps via `getRelationFromMap`. Relation composition and inversion manipulate domain/range dimensions.

## Dependencies
Uses flat linear constraints, Presburger `IntegerRelation` and matrices, affine expressions, op definitions, and forward declarations for affine ops/maps.

## Integration points
This is the backbone for affine dependence analysis, computation slicing, memref region construction, and loop transformation legality checks.

## Risks
Semi-affine maps are frequently unsupported. The deprecated `FlatAffineRelation` has independent domain/range counters that may diverge from Presburger space metadata, so new code should avoid extending that model.

## Test/build signals
Tests should validate domain extraction from `affine.for`, `affine.parallel`, and `affine.if`; affine-map relation construction; map composition; and failure on unsupported semi-affine expressions.
