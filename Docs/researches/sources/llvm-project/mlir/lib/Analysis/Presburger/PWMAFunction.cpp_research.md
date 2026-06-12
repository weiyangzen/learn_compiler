# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/PWMAFunction.cpp

## Purpose

`PWMAFunction.cpp` implements piecewise multi-affine functions over Presburger domains. A `PWMAFunction` is a disjoint union of pieces, where each piece has a `PresburgerSet` domain and a `MultiAffineFunction` output. The file provides point evaluation, equality checks, lexicographic min/max union, output projection, division merging, and conversion of multi-affine outputs into Presburger relations.

This is the bridge between Presburger sets/relations and symbolic affine output values: it lets relation algorithms represent lexicographic optima as piecewise affine functions.

## Important APIs/data structures

- `MultiAffineFunction` stores a `PresburgerSpace`, an output `IntMatrix`, and a `DivisionRepr` for local floor divisions used by output expressions.
- `PWMAFunction::Piece` pairs a `PresburgerSet domain` with a `MultiAffineFunction output`.
- `MultiAffineFunction::assertIsConsistent()` enforces row/column counts, local division counts, and complete division representations.
- `MultiAffineFunction::valueAt()` evaluates division values, appends a homogeneous constant, and post-multiplies the output matrix.
- `MultiAffineFunction::getAsRelation()` converts output expressions into range variables plus equalities.
- `MultiAffineFunction::getLexSet()` builds the set where one function is lexicographically less or greater than another.
- `PWMAFunction::unionFunction()`, `unionLexMin()`, and `unionLexMax()` combine functions while resolving overlaps with a tiebreaker.
- `PWMAFunction::getDomain()`, `isEqual()`, `addPiece()`, `removeOutputs()`, and `valueAt()` expose the main piecewise-function operations.

## Control Flow

`PWMAFunction::getDomain()` starts from the empty domain space and unions every piece domain. `addPiece()` asserts the new piece is internally consistent and integer-disjoint from the current domain before appending it.

`MultiAffineFunction::valueAt()` expects a point over domain plus symbols. It asks `DivisionRepr::divValuesAt()` for local floor-division values, appends those and a trailing `1`, then evaluates each output row as an affine expression.

Equality works by relation semantics. A `MultiAffineFunction` is converted to an `IntegerRelation` and compared either globally or after intersecting a supplied domain. A `PWMAFunction` first compares compatible spaces and equal domains, then checks every pair of overlapping pieces for equal outputs on their common domain.

`mergeDivs()` aligns two compatible `MultiAffineFunction`s by copying local divisions from one into the other, inserting matching local variables/output columns, and removing duplicate divisions through a callback that updates spaces and output matrices. `getLexSet()` uses this merged local space, adds division constraints, and accumulates lexicographic level sets with strict `<` or `>` bounds.

`unionFunction()` iterates each piece in `this`, subtracting domains where pieces from the other function win the tiebreaker, adds those winning regions with the other output, adds the remaining original region, then adds regions that exist only in the other function.

## Dependencies

- `PWMAFunction.h` declares the public classes and methods implemented here.
- `IntegerRelation`, `IntegerPolyhedron`, `PresburgerRelation`, and `PresburgerSet` provide domain/relation algebra.
- `PresburgerSpace` provides domain/range/symbol/local layout management.
- `Utils.h` supplies division bounds and coefficient helpers such as `getDivUpperBound()`, `getDivLowerBound()`, and `getNegatedCoeffs()`.
- LLVM ADT utilities provide `SmallVector`, `ArrayRef`, `function_ref`, STL algorithms, and printing.

## Integration Points

- `PresburgerRelation::findSymbolicIntegerLexMin/Max()` consumes `PWMAFunction` through `SymbolicLexOpt`.
- `Simplex` symbolic lexicographic optimization records outputs as `MultiAffineFunction` pieces.
- Division handling must stay aligned with `DivisionRepr` and relation local variable conventions from `Utils.cpp` and `IntegerRelation`.
- Printing/dumping integrates with LLVM `raw_ostream` debugging.

## Risks

- `getLexSet()` only implements `LT` and `GT`; `GE`, `LE`, `EQ`, and `NE` assert as unimplemented.
- `valueAt()` dereferences optional division values without checking for unresolved cyclic or missing division representations; consistency depends on `divs.hasAllReprs()` and evaluable division order.
- `unionFunction()` relies on the tiebreaker returning disjoint, correctly restricted sets. Incorrect tiebreakers can violate `addPiece()` disjointness assertions.
- Space compatibility ignores locals in some contexts, so local alignment through `mergeDivs()` is critical before subtracting/evaluating output expressions.
- `getAsRelation()` manually lays out domain/range/symbol/local coefficients; off-by-one mistakes in future edits would silently change relation semantics.

## Test/build signals

- Build coverage comes from compiling MLIR Analysis Presburger sources and headers together.
- Unit tests should exercise point evaluation with local divisions, equality on overlapping piece domains, disjointness assertions in `addPiece()`, output removal, and `unionLexMin/Max()`.
- Regression tests should include functions with duplicate divisions so `mergeDivs()` and `DivisionRepr::removeDuplicateDivs()` are covered.
- Assertion-enabled builds are important because many invalid spaces, dimensions, and unimplemented comparison modes are guarded only by `assert`.
