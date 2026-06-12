# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/IntegerRelation.h

## Purpose
`IntegerRelation.h` defines the core Presburger representation for integer tuple relations and integer polyhedra. It models affine equality and inequality constraints over domain, range, symbol, and local variables, supporting exact and approximate operations used throughout MLIR affine and Presburger analyses.

## Important APIs/Data Structures
`BoundType` identifies equality, lower-bound, and upper-bound operations. `IntegerRelation` stores a `PresburgerSpace`, an equality `IntMatrix`, and an inequality `IntMatrix`; each constraint row has one coefficient per variable plus a constant column. The `Kind` enum supports LLVM-style class discrimination for derived constraint systems.

Major APIs include universe/empty construction, cloning, space/id management, append/intersection/subset/equality, row and coefficient accessors, variable insertion/removal/conversion, constraint addition/removal, lexicographic optimization, emptiness checks, sampling, volume overapproximation, point containment, local floor-div/modulo construction, projection, simplification, redundancy removal, symbol/local alignment, relation composition, domain/range operations, symbolic lexmin/lexmax, subtraction, and printing.

`IntegerPolyhedron` is a set-oriented subclass with zero domain variables. It constrains dimensions to `VarKind::SetDim` and returns set-specific intersections and subtraction.

## Control Flow
Most operations mutate the relation in place by modifying the space and constraint matrices together. Adding variables inserts zero coefficient columns. Adding constraints appends rows. Projection eliminates variables through equality substitution or Fourier-Motzkin elimination. Simplification applies GCD tightening, duplicate removal, local-var elimination, and redundancy checks. Relation operations align spaces, merge locals/symbols, add constraints, and project existential variables as needed.

## Dependencies
The header depends on `Fraction`, `Matrix`, `PresburgerSpace`, and Presburger utilities, plus LLVM `DynamicAPInt`, `SmallVector`, `LogicalResult`, `Sequence`, and optional values. It forward-declares `PresburgerSet`, `PresburgerRelation`, and `SymbolicLexOpt`.

## Integration Points
This is the foundational type for `FlatLinearConstraints`, `PresburgerRelation`, `LinearTransform`, Barvinok helpers, and piecewise affine functions. MLIR affine and loop analyses convert between IR constructs and these relations to reason about bounds, dependence, emptiness, and sampling.

## Risks
Several APIs are intentionally expensive, including exact equality/subset checks and integer sampling. Some projection operations may not be integer exact. `int64_t` accessors assert if `DynamicAPInt` values do not fit. Many operations require compatible spaces, no symbols, or known division locals; violations often assert. Constraint explosion is guarded by a fixed heuristic factor, and approximation APIs such as volume can overcount or return infinity.

## Test/Build Signals
Tests should cover construction, constraint mutation, local div/mod representation, GCD emptiness, integer sampling, rational/integer lexmin, projection exactness cases, domain/range composition, symbol/local merging, redundancy removal, and `IntegerPolyhedron` set behavior. Build signals include changes in matrix storage, `PresburgerSpace` ordering, and LLVM `DynamicAPInt` conversions.
