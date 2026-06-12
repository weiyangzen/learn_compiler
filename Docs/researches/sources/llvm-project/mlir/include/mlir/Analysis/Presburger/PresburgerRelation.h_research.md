# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/PresburgerRelation.h

## Purpose
`PresburgerRelation.h` declares union-of-relation types for Presburger arithmetic. `PresburgerRelation` represents a union of `IntegerRelation` disjuncts in one space, while `PresburgerSet` specializes it for set spaces with no domain variables.

## Important APIs/Data Structures
`PresburgerRelation` stores a local-free `PresburgerSpace` and `SmallVector<IntegerRelation, 2>` disjuncts. Static factories create universe and empty relations. Public APIs cover space/count queries, space mutation, variable insertion/conversion, disjunct access, in-place and functional union, intersection, domain/range intersection, domain/range extraction, inverse, composition, apply-domain/range, symbolic lexmin/lexmax, point containment, complement, subtraction, subset/equality checks, emptiness/universe checks, convexity checks, integer sampling, volume overapproximation, coalescing, local-division normalization, simplification, full-dimensional checks, and printing.

`PresburgerSet` forwards relation operations with set return types and asserts zero domain/local variables.

## Control Flow
Operations generally iterate over disjuncts. Union appends disjuncts. Intersection combines each disjunct pair. Composition/inversion mutate the relation algebraically by delegating to `IntegerRelation`. Complement and subtraction require local variables in relevant sets to have division representations. Coalescing applies heuristics to remove redundant or mergeable disjuncts.

## Dependencies
The header depends on `IntegerRelation.h` and optional values. It uses `PresburgerSpace`, `PresburgerSet`, `IntegerPolyhedron`, `DynamicAPInt`, and `SmallVector`.

## Integration Points
This is the public union layer above convex `IntegerRelation`. It integrates with symbolic optimization, piecewise affine functions, Barvinok chamber decomposition, and analyses that need non-convex sets or relations represented as disjunctions.

## Risks
Disjuncts may overlap; most operations do not maintain disjointness. Volume computation simply sums disjunct overapproximations and can significantly overcount. Some operations require all locals to be represented as floor divisions. `findIntegerSample` should not be called on unbounded disjuncts. Equality/subset can be expensive, while obvious checks are intentionally incomplete. Space mutation with locals has assertion-sensitive preconditions.

## Test/Build Signals
Tests should cover empty/universe factories, overlapping disjunct unions, pairwise intersection, complement/subtraction with division locals, coalescing, symbolic lexmin/lexmax, relation inverse and composition, domain/range extraction, point containment, sample finding, volume overcounting behavior, and set-specialized return types.
