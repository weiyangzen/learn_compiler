# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/Simplex.h

## Purpose
This header declares the core Presburger simplex analysis classes used to reason about integer and rational affine constraint systems. It covers tableau construction, equality/inequality insertion, emptiness detection, redundancy checks, bounded optimization, integer sample search, rational and integer lexicographic minima, and symbolic lexicographic optimization over parameter domains.

## Important APIs/Data Structures
`SimplexBase` is the shared tableau base. It owns the integer tableau, row/column unknown mappings, variable and constraint unknown metadata, the empty-state flag, redundant-row count, symbol count, and rollback logs. Its public API exposes `addInequality`, `addEquality`, `appendVariable`, `addDivisionVariable`, `intersectIntegerRelation`, `isEmpty`, snapshots, rollback, and printing.

`SimplexBase::Unknown` models either a variable or a constraint in row or column orientation. `Pivot` identifies a tableau row/column exchange. `UndoLogEntry` records reversible changes such as removing constraints or variables, unmarking empty/redundant states, and restoring a basis.

`LexSimplexBase` extends `SimplexBase` for lexicographic pivoting. It uses the big-M column, requires basis snapshots, supports appending symbolic variables, moving rows to columns while maintaining lexicopositive basis transforms, adding integer cuts, and selecting lexicographically preferred pivot columns.

`LexSimplex` provides non-symbolic lexicographic optimization: `findRationalLexMin`, `findIntegerLexMin`, `isSeparateInequality`, and `isRedundantInequality`.

`SymbolicLexOpt` stores a `PWMAFunction` from symbols to lexopt values and a `PresburgerSet` domain where optimization is unbounded. `SymbolicLexSimplex` computes symbolic integer lexmins over an `IntegerPolyhedron` symbol domain, with constructors that select symbol variables by bit vector, subrange, or relation symbol kind.

`Simplex` implements the normal pivot rule. It adds consistency-restoring inequalities, computes row/expression optima, detects boundedness, marks redundant constraints, computes integer bounds, checks flatness/unboundedness/subset relations, finds integer samples, classifies inequalities as `Redundant`, `Cut`, or `Separate`, and returns current rational or integral samples.

`SimplexRollbackScopeExit` is a small RAII helper that snapshots a `SimplexBase` and rolls back on destruction.

## Control Flow
Clients construct a simplex from a variable count or an `IntegerRelation`, then add constraints through `addInequality`, `addEquality`, `addDivisionVariable`, or `intersectIntegerRelation`. In `Simplex`, each new inequality attempts to restore a consistent tableau immediately; failure marks the system empty. In `LexSimplexBase`, inequalities are appended without immediate consistency work, and queries such as lexmin trigger pivoting.

Pivoting exchanges a row unknown and a column unknown and rewrites the tableau representation of remaining rows. Optimization searches repeatedly choose pivot columns/rows according to the normal or lexicographic rule until an optimum, unbounded direction, or contradiction is found.

Integer sampling and integer lexmins refine rational tableau samples using cuts and basis reduction. `SymbolicLexSimplex` runs the integer lexmin algorithm over a symbolic domain, doing non-branching pivots when a symbolic predicate is uniform across the domain and splitting the symbol domain when the predicate depends on parameter values.

Rollback is log driven: a snapshot records a point in `undoLog`, and `rollback` replays inverse operations until the log returns to that point. Basis-preserving snapshots additionally restore saved column unknown state.

## Dependencies
The header depends on Presburger support types from `Fraction.h`, `IntegerRelation.h`, `Matrix.h`, `PWMAFunction.h`, and `Utils.h`. It uses `DynamicAPInt` coefficients, `IntMatrix` tableaux, `IntegerPolyhedron`, `PresburgerSet`, `PresburgerSpace`, `PWMAFunction`, `MaybeOptimum`, `SmallBitVector`, `SmallVector`, `LogicalResult`, `ArrayRef`, `raw_ostream`, and `std::optional`.

## Integration Points
This is a central service for MLIR Presburger analyses and transformations that need feasibility, subset, redundancy, bound, lexmin, or sample queries over affine integer relations. Other Presburger classes can pass `IntegerRelation`/`IntegerPolyhedron` objects into these classes and consume `MaybeOptimum`, integer samples, symbolic piecewise functions, or redundancy classifications.

The public constructors and query APIs isolate clients from tableau internals, while protected/private hooks support cooperation between `SimplexBase`, `Simplex`, `LexSimplexBase`, `LexSimplex`, and `SymbolicLexSimplex`. `SimplexRollbackScopeExit` integrates with speculative callers that need transient constraints.

## Risks
The algorithms are sensitive to tableau orientation invariants, fixed column layout, big-M semantics, and the distinction between rational consistency and integer feasibility. Incorrect rollback or basis restoration can leave stale row/column mappings. Symbolic lexmin adds risk around domain splitting, integer cut soundness, and ensuring symbols are selected consistently with the relation space.

APIs use raw coefficient arrays where length and ordering must match the current variable count and constant-position convention. Several operations are documented as requiring bounded or non-empty states; callers violating those preconditions can get assertions or invalid results.

## Test/Build Signals
Build coverage should include compilation of downstream Presburger users against all declarations and virtual overrides. Behavioral tests should exercise empty systems, redundant and duplicate constraints, equality expansion, rollback after transient constraints, rational optima, integer bounds, integer samples, unbounded directions, lexicographic minima, symbolic lexmins with and without domain splitting, and division-variable constraints.
